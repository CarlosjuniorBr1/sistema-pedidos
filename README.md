# Modelo de Domínio com Spring Boot

Este projeto foi desenvolvido como estudo de **Modelagem de Domínio** utilizando **Spring Boot**. O objetivo é demonstrar a criação de entidades, seus relacionamentos e a persistência dos dados com **Spring Data JPA** em um banco de dados **H2** em memória.

O domínio implementado representa um sistema simples de pedidos, contendo clientes, produtos, pedidos e itens de pedido, explorando relacionamentos como **One-to-Many**, **Many-to-One** e chaves compostas.

## Tecnologias utilizadas

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- Banco de dados H2
- Maven

## Modelo de Domínio

O projeto possui as seguintes entidades:

- **Client** – Cliente do sistema.
- **Product** – Produtos disponíveis.
- **Order** – Pedido realizado pelo cliente.
- **OrderItem** – Itens pertencentes a um pedido.
- **OrderStatus** – Enum responsável pelo status do pedido.

Os relacionamentos implementados permitem representar um cenário real de compras, onde:

- Um cliente pode possuir vários pedidos.
- Um pedido possui vários itens.
- Cada item está associado a um produto.
- O valor total do pedido pode ser calculado a partir dos itens.

## Funcionalidades

- Cadastro automático de dados para testes utilizando `CommandLineRunner`.
- Persistência de entidades com Spring Data JPA.
- API REST para consulta de pedidos.
- Banco H2 em memória para facilitar os testes e o desenvolvimento.

## Como executar

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```

2. Entre na pasta do projeto:

```bash
cd seu-repositorio
```

3. Execute a aplicação:

```bash
./mvnw spring-boot:run
```

ou

```bash
mvn spring-boot:run
```

## Console H2

Após iniciar a aplicação, o console do H2 estará disponível em:

```
http://localhost:8080/h2-console
```

Configuração padrão:

- **JDBC URL:** `jdbc:h2:mem:testdb`
- **User:** `sa`
- **Password:** *(vazia)*

## Endpoint disponível

Consultar um pedido pelo ID:

```
GET /orders/{id}
```

Exemplo:

```
GET http://localhost:8080/orders/1
```

## Objetivo

Este projeto foi desenvolvido para fins de aprendizado, com foco na implementação de um **modelo de domínio** utilizando as principais ferramentas do ecossistema Spring, explorando conceitos de persistência de dados, relacionamentos entre entidades e construção de APIs REST.

---

Projeto desenvolvido como estudo utilizando **Spring Boot**, **Spring Data JPA** e **H2 Database**.