* Tem acesso ao objeto de requisição/resposta da rota que chamou a função de middleware, chamada antes do controller
* Pode ser criado como uma classe ou uma função
* Criando como função, acompanha o decorator @Injectable

### Registrando no módulo:
Selecionar o direcionamento do middleware (qual rota), ou para um controller usando MiddlewareConsumer, e para que tipo de requisição. Exemplo:
```typescript
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes({ path: 'cats', method: RequestMethod.GET });
  }
}
```
**Middleware sequênciais:** use() 
`consumer.apply(cors(), helmet(), logger).forRoutes(CatsController);`

**Docs:**
https://docs.nestjs.com/middleware