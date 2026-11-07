O nestjs já provê autenticação, pela integração com o Passport: https://www.passportjs.org
**O que vem com a autenticação do Nestjs**
* Guards: Abstração do NestJS que intercepta a requisição e checa as permissões. Eles rodam antes do route handler (método da rota)

* Strategies: Conceito nativo do Passport. É uma classe responsável por verificar uma credencial (como login por senha ou token JWT) e retornar um objeto de usuário validado.

* Decorators: Usados para aplicar os Guards nas rotas (@UseGuards(AuthGuard('jwt'))) e para extrair os dados da requisição (@Req()).
A requisição chega → O Guard aciona a Strategy → A Strategy valida os dados → O usuário validado é anexado em req.user → O controller é executado.

## 1. Instalação das Dependências

Instale os pacotes do Passport, JWT e Bcrypt para o hash seguro de senhas. Inclua também as tipagens de desenvolvimento necessárias para TypeScript:

```bash
npm install @nestjs/passport @nestjs/jwt passport passport-jwt passport-local bcrypt
npm install -D @types/passport-jwt @types/passport-local @types/bcrypt

```

## 2. Serviço de Usuários (`users.service.ts`)

Este serviço é responsável por consultar a tabela `profiles` e validar o *hash* da senha do usuário.

```typescript
// users/users.service.ts
import { Injectable } from "@nestjs/common";
import * as bcrypt from "bcrypt";

@Injectable()
export class UsersService {
  constructor(private readonly db: DatabaseService) {} // Substitua pela sua instância do ORM

  async findByRE(RE: string) {
    return this.db.profiles.findOne({ where: { RE } });
  }

  async validateCredentials(RE: string, password: string) {
    const user = await this.findByRE(RE);
    if (!user) return null;
    
    // Compara a senha informada com o hash salvo no banco
    const isMatch = await bcrypt.compare(password, user.password);
    return isMatch ? user : null;
  }
}

```

## 3. Serviço de Autenticação (`auth.service.ts`)

Gera o token JWT após o usuário ter as credenciais aprovadas. É aqui que construímos o *payload* (o pacote de informações criptografadas dentro do token).

```typescript
// auth/auth.service.ts
import { Injectable, UnauthorizedException } from "@nestjs/common";
import { JwtService } from "@nestjs/jwt";
import { UsersService } from "../users/users.service";

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,
    private readonly jwtService: JwtService,
  ) {}

  async validateUser(RE: string, password: string) {
    const user = await this.usersService.validateCredentials(RE, password);
    if (!user) throw new UnauthorizedException();
    
    const { password: _, ...result } = user;
    return result; // Retorna os dados do profile omitindo a senha
  }

  async login(user: any) {
    // Monta o payload incluindo o registro e definindo o cargo padrão
    const payload = { 
      sub: user.id, 
      RE: user.RE, 
      cargo: user.cargo || 'leitor' 
    };
    
    return {
      access_token: await this.jwtService.signAsync(payload),
    };
  }
}

```

## 4. Estratégias do Passport

### Estratégia Local (Rota de Login)

Usada exclusivamente no endpoint de login para interceptar os dados enviados no corpo da requisição e repassá-los para o serviço de validação.

```typescript
// auth/local.strategy.ts
import { Strategy } from "passport-local";
import { PassportStrategy } from "@nestjs/passport";
import { Injectable, UnauthorizedException } from "@nestjs/common";
import { AuthService } from "./auth.service";

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(private readonly authService: AuthService) {
    // Mapeamos o campo padrão 'username' do Passport para a chave utilizada (RE)
    super({ usernameField: "RE" });
  }

  async validate(RE: string, password: string) {
    const user = await this.authService.validateUser(RE, password);
    if (!user) throw new UnauthorizedException();
    return user; 
  }
}

```

### Estratégia JWT (Rotas Protegidas)

Inspeciona cada requisição recebida nos endpoints protegidos, extrai o token JWT do cabeçalho `Authorization` e verifica se ele ainda é válido.

```typescript
// auth/jwt.strategy.ts
import { ExtractJwt, Strategy } from "passport-jwt";
import { PassportStrategy } from "@nestjs/passport";
import { Injectable } from "@nestjs/common";

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor() {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: process.env.JWT_SECRET,
    });
  }

  async validate(payload: any) {
    // O objeto retornado aqui será automaticamente injetado em req.user
    return { 
      userId: payload.sub, 
      RE: payload.RE, 
      cargo: payload.cargo 
    };
  }
}

```

## 5. Módulo e Controller

### Configurando o AuthModule

Agrupa os *providers* e configura as propriedades do módulo JWT (como a chave secreta e o tempo de expiração dos tokens).

```typescript
// auth/auth.module.ts
import { Module } from "@nestjs/common";
import { JwtModule } from "@nestjs/jwt";
import { PassportModule } from "@nestjs/passport";
import { UsersModule } from "../users/users.module";
import { AuthController } from "./auth.controller";
import { AuthService } from "./auth.service";
import { LocalStrategy } from "./local.strategy";
import { JwtStrategy } from "./jwt.strategy";

@Module({
  imports: [
    UsersModule,
    PassportModule,
    JwtModule.register({
      secret: process.env.JWT_SECRET,
      signOptions: { expiresIn: "1h" }, // O token vai expirar após 1 hora
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, LocalStrategy, JwtStrategy],
})
export class AuthModule {}

```

### Expondo a Rota de Autenticação

A porta de entrada inicial onde a `LocalStrategy` entra em ação.

```typescript
// auth/auth.controller.ts
import { Controller, Post, UseGuards, Request } from "@nestjs/common";
import { AuthGuard } from "@nestjs/passport";
import { AuthService } from "./auth.service";

@Controller("auth")
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @UseGuards(AuthGuard("local"))
  @Post("login")
  async login(@Request() req) {
    // Como o Guard de Autenticação Local agiu antes, o req.user já contém os dados confiáveis do banco
    return this.authService.login(req.user);
  }
}

```

## 6. Protegendo Rotas Existentes

A partir deste momento, aplicar a autenticação em qualquer recurso exige apenas a utilização do Guard configurado.

```typescript
// profiles/profiles.controller.ts
import { Controller, Get, UseGuards, Request } from "@nestjs/common";
import { AuthGuard } from "@nestjs/passport";

@Controller("profiles")
export class ProfilesController {
  
  @UseGuards(AuthGuard("jwt"))
  @Get("me")
  getProfile(@Request() req) {
    return req.user; // O payload que devolvemos no JwtStrategy.validate()
  }
}

```