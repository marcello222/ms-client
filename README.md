# ms-client

Microsserviço de clientes do sistema de gestão de pedidos, trabalho em grupo da fase 4 da Pós Tech FIAP em Arquitetura e Desenvolvimento Java.

Faz o cadastro, a consulta, a atualização e a remoção de clientes, e se registra no Eureka para ser encontrado pelos outros serviços.

## Stack

Java 17, Spring Boot 3, Spring Data JPA, PostgreSQL, Spring Cloud Netflix Eureka, MapStruct, springdoc (Swagger), JUnit 5, Mockito e Cucumber.

## Endpoints

| Método | Rota | O que faz | Respostas |
|---|---|---|---|
| POST | `/clients` | Cria um cliente | 201, 400 (dados inválidos), 409 (e-mail já usado) |
| GET | `/clients` | Lista os clientes | 200 |
| GET | `/clients/{id}` | Busca um cliente | 200, 404 |
| PUT | `/clients/{id}` | Atualiza só os campos enviados | 200, 404, 409 |
| DELETE | `/clients/{id}` | Remove um cliente | 204, 404 |

Exemplo de corpo:

```json
{
  "name": "João Alberto",
  "email": "joao@exemplo.com",
  "phone": "11 99999-0000"
}
```

## Como executar

Você precisa de Java 17, de um PostgreSQL com o banco `ms-cliente` e, para o registro do serviço, de um Eureka em `localhost:8081`.

```shell
export USER_POSTGRES=postgres
export PASSWORD_POSTGRES=sua-senha
sh mvnw spring-boot:run
```

O perfil `dev` usa uma porta aleatória, que aparece no log. Para usar uma porta fixa:

```shell
sh mvnw spring-boot:run -Dspring-boot.run.arguments=--server.port=8080
```

O Swagger fica em `/swagger-ui/index.html`.

## Testes

```shell
sh mvnw test
```

Os testes usam H2 em memória, então não dependem do PostgreSQL nem do Eureka.
