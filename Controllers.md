# Controllers:
São responsáveis por orquestrar requisições HTTP que vem para a API (GET,POST,PUT,PATCH,DELETE) e enviar uma resposta de volta para o cliente (status code, mensagem de erro, conteúdo,...)
Você declara as rotas da aplicação por ele, e os métodos disponíveis para cada rota. Também acontece a injeção de dependências dentro do controller.

### Decorators: 
Adicionam metadados (informações adicionais) as rotas criadas, que o Nest usa para conectar as requisições as rotas certas. Ex.: @Controller, @Injectable
<img width="500" height="320" alt="image" src="https://github.com/user-attachments/assets/a5ae0f68-69f7-4516-a73e-0b7a71ee62bf" />

**Decorator para caminho específico**: Você pode específicar a caminho de rota para a requisição. Ex: @Get('categorias') -> GET/produtos/categorias

### Manipular respostas:
O método nativo do nest já transforma a resposta que veio em array/objeto em JSON, se veio um valor primitivo (int,string,bool) ele envia esse valor.
O valor de código de estatos padrão é 200 | Post: 201
### Acessar o corpo da requisição:
é possível acessar através de decorators, como @Body e @Query

### Exemplo:
``` typescript
@Controller('categories')
export class CategoryController {
  constructor(private readonly categoryService: CategoryService) {}

  @Get(':id')
  async findOne(@Param('id', ParseIntPipe) id: number) {
    return this.categoryService.findOneCategory(id);
  }

  @Post()
  @HttpCode(HttpStatus.CREATED)
  async create(@Body() createCategoryDto: CreateCategoryDto) {
    return this.categoryService.createCategory(createCategoryDto);
  }

  @Patch(':id')
  async update(
    @Param('id', ParseIntPipe) id: number,
    @Body() updateCategoryDto: UpdateCategoryDto,
  ) {
    return this.categoryService.updateCategory(id, updateCategoryDto);
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  async remove(@Param('id', ParseIntPipe) id: number) {
    return this.categoryService.deleteCategory(id);
  }
}
```