# Baozi Store — API REST

API REST simples para a Baozi Store (loja de pão chinês), com cadastro de **clientes**, **produtos** e **pedidos**.
Trabalho da disciplina Desenvolvimento Web Back-End (UNINTER).

## Tecnologias

- Java 17
- Spring Boot 3 (Spring Web + Spring Data JPA + Validation)
- Banco relacional H2 (salvo em arquivo em `./data/`)
- Maven (wrapper incluso — não precisa instalar)

## Como rodar

Pré-requisito: JDK 17 ou superior.

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8080`.
O console do banco fica em `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:file:./data/baozistore`, usuário `sa`, sem senha).

## Estrutura (MVC)

```
src/main/java/br/com/baozistore
├── model/        Cliente, Produto, Pedido (entidades JPA) e PedidoRequest
├── repository/   ClienteRepository, ProdutoRepository, PedidoRepository (JpaRepository)
└── controller/   ClienteController, ProdutoController, PedidoController, TratadorDeErros
```

## Entidades

| Entidade | Campos |
|---|---|
| Cliente | `id` (Long), `nome` (String), `clienteDesde` (LocalDate) |
| Produto | `id` (Long), `nome` (String), `preco` (BigDecimal), `estoque` (Boolean) |
| Pedido  | `id` (Long), `cliente` (FK `cliente_id`), `produto` (FK `produto_id`), `quantidade` (Integer) |

## Endpoints

| Método | Rota | Descrição | Sucesso |
|---|---|---|---|
| POST | `/clientes` | Cadastra cliente | 201 |
| GET | `/clientes` | Lista clientes | 200 |
| GET | `/clientes/{id}` | Consulta cliente por ID | 200 / 404 |
| PUT | `/clientes/{id}` | Atualiza cliente | 200 / 404 |
| DELETE | `/clientes/{id}` | Apaga cliente | 204 / 404 |
| POST | `/produtos` | Cadastra produto | 201 |
| GET | `/produtos` | Lista produtos | 200 |
| GET | `/produtos/{id}` | Consulta produto por ID | 200 / 404 |
| PUT | `/produtos/{id}` | Atualiza produto | 200 / 404 |
| DELETE | `/produtos/{id}` | Apaga produto | 204 / 404 |
| POST | `/pedidos` | Registra pedido | 201 |
| GET | `/pedidos` | Lista pedidos | 200 |
| GET | `/pedidos/{id}` | Consulta pedido por ID | 200 / 404 |
| PUT | `/pedidos/{id}` | Atualiza pedido | 200 / 404 |
| DELETE | `/pedidos/{id}` | Apaga pedido | 204 / 404 |

### Exemplos de corpo (JSON)

```json
POST /clientes
{ "nome": "JoãoPedro5403075", "clienteDesde": "2026-11-28" }

POST /produtos
{ "nome": "Baozi de porco", "preco": 6.50, "estoque": true }

POST /pedidos
{ "clienteId": 1, "produtoId": 1, "quantidade": 6 }
```

Erros voltam como `{ "erro": "mensagem" }`: 400 para dados inválidos ou cliente/produto inexistente no pedido,
409 ao tentar apagar um cliente ou produto que tem pedidos.

## Postman

Importe `postman/baozi-store.postman_collection.json` no Postman.

## Diagrama de caso de uso

![Caso de uso](docs/caso-de-uso.png)
