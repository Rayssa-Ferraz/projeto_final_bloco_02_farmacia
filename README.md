# 💊 Projeto Final Bloco 02 - E-commerce de Farmácia (Spring Boot)

## 🎯 Objetivo

Desenvolvimento de uma API RESTful completa para um sistema de Comércio Eletrônico de Farmácia, utilizando o framework **Spring Boot** e o Banco de Dados **MySQL**.

Este projeto foi desenvolvido como parte do Performance Goal Check do Bloco 02 da Generation Brasil, demonstrando proficiência em **CRUDs (Create, Read, Update, Delete)**, **Relacionamentos (One-to-Many)**, e **Segurança com JWT**.

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Java 17
- **Framework:** Spring Boot 3.x
- **Persistência:** Spring Data JPA
- **Banco de Dados:** MySQL (com HikariCP Connection Pool)
- **Documentação:** Springdoc OpenAPI (Swagger UI)
- **Segurança (Extra):** Spring Security + JSON Web Tokens (JWT)
- **Testes:** Testado via API (Insomnia/Postman). As dependências JUnit 5 e H2 Database foram incluídas no projeto, mas não houve implementação de testes unitários.

## 🏗️ Arquitetura e Estrutura de Dados

### Diagrama de Entidade-Relacionamento (DER)

O sistema é baseado em um relacionamento **Um para Muitos (One-to-Many)** entre as entidades `Categoria` e `Produto`.

- **Categoria:** Possui uma lista de Produtos.
- **Produto:** Pertence a uma única Categoria.

### Entidades

| Entidade              | Campos Principais                                            | Relacionamento            |
| --------------------- | ------------------------------------------------------------ | ------------------------- |
| **`Categoria`**       | `id`, `nome` (Máscara, Higiene, Medicamentos)                | One-to-Many com Produto   |
| **`Produto`**         | `id`, `nome`, `preco`, `validade`, `estoque`                 | Many-to-One com Categoria |
| **`Usuario` (Extra)** | `id`, `nome`, `usuario` (email), `senha`, `foto`, `dataNascimento` | Não relacional            |

## ✨ Funcionalidades Implementadas

### 1. Funcionalidades Principais (CRUDs)

Implementação dos 6 métodos CRUD para cada recurso, com tratamento de exceções (HTTP Status Codes):

| Recurso       | Método  | Rota                          | Descrição                                                    |
| ------------- | ------- | ----------------------------- | ------------------------------------------------------------ |
| **Categoria** | GET     | `/categorias`                 | Lista todas as Categorias                                    |
| **Categoria** | GET     | `/categorias/{id}`            | Busca Categoria por ID                                       |
| **Categoria** | **GET** | **`/categorias/tipo/{tipo}`** | **Busca Categoria pelo Tipo (campo `tipo` na URL)**          |
| **Categoria** | POST    | `/categorias`                 | Cria uma nova Categoria                                      |
| **Categoria** | PUT     | `/categorias`                 | Atualiza uma Categoria existente                             |
| **Produto**   | GET     | `/produtos`                   | Lista todos os Produtos                                      |
| **Produto**   | POST    | `/produtos`                   | Cria um novo Produto (com Categoria ID)                      |
| **Produto**   | PUT     | `/produtos`                   | Atualiza um Produto                                          |
| **Produto**   | DELETE  | `/produtos/{id}`              | Deleta um Produto                                            |
| **Produto**   | GET     | `/produtos/nome/{nome}`       | Busca Produtos por Nome                                      |
| **Produto**   | **GET** | **`/produtos/menorpreco`**    | **Lista Produtos ordenados por Preço em ordem Crescente.**   |
| **Produto**   | **GET** | **`/produtos/maiorpreco`**    | **Lista Produtos ordenados por Preço em ordem Decrescente.** |

### 2. Funcionalidade Extra: Segurança JWT

O projeto foi estendido com um módulo de segurança robusto utilizando **Spring Security** e **JSON Web Tokens (JWT)**.

| Recurso     | Método              | Rota                  | Descrição                                      | Status de Segurança            |
| ----------- | ------------------- | --------------------- | ---------------------------------------------- | ------------------------------ |
| **Usuário** | POST                | `/usuarios/cadastrar` | Cria um novo Usuário.                          | **Público (permitAll)**        |
| **Usuário** | POST                | `/usuarios/logar`     | Autentica o Usuário e **retorna o Token JWT**. | **Público (permitAll)**        |
| **Usuário** | GET                 | `/usuarios/all`       | Lista todos os usuários.                       | **Protegido (requires Token)** |
| **Geral**   | Qualquer outra rota |                       |                                                | **Protegido (requires Token)** |

## 🚀 Como Rodar o Projeto Localmente

### Pré-requisitos

1. **JDK 17** ou superior instalado.
2. **IDE Spring Tool Suite (STS)** ou VS Code/IntelliJ.
3. **MySQL Server** rodando na porta padrão (`3306`).
4. **Postman/Insomnia** para testes de API.

### Configuração do Banco de Dados

1. Crie um banco de dados vazio chamado `db_farmacia` no seu MySQL.
2. Configure as credenciais de acesso no arquivo `src/main/resources/application.properties`:

```
# Exemplo de configuração:
spring.datasource.url=jdbc:mysql://localhost:3306/db_farmacia?createDatabaseIfNotExist=true&serverTimezone=America/Sao_Paulo
spring.datasource.username=root
spring.datasource.password=sua_senha_mysql
```

### Inicialização

1. Clone o repositório:

   ```
   git clone [https://github.com/Rayssa-Ferraz/projeto_final_bloco_02_farmacia.git](https://github.com/Rayssa-Ferraz/projeto_final_bloco_02_farmacia.git)
   ```

2. Abra o projeto no STS.

3. Execute a classe principal `FarmaciaApplication.java` como uma "Spring Boot App".

4. A API estará rodando em `http://localhost:8080`.

## 📬 Convite (Endpoints para Teste)

Siga a ordem abaixo para testar o fluxo completo de segurança e dados.

### A. Cadastro de Usuário (Público)

**POST** `http://localhost:8080/usuarios/cadastrar`

```
{
  "nome": "Root",
  "usuario": "root@farmacia.com.br",
  "senha": "rootroot",
  "foto": "[https://i.imgur.com/usuario.png](https://i.imgur.com/usuario.png)",
  "dataNascimento": "22/09/1990"
}
```

### B. Login e Geração do Token (Público)

**POST** `http://localhost:8080/usuarios/logar`

```
{
  "usuario": "root@farmacia.com.br",
  "senha": "rootroot"
}
```

> **Retorno:** Copie o valor completo do campo `token` (`Bearer ...`).

### C. Criação de Categoria (Protegido - Exige Token)

**POST** `http://localhost:8080/categorias`

| Header              | Valor                        |
| ------------------- | ---------------------------- |
| **`Authorization`** | `Bearer <COLE O TOKEN AQUI>` |

```
{
  "nome": "Medicamentos",
  "descricao": "Produtos controlados e de venda livre"
}
```

### D. Criação de Produto (Protegido - Exige Token)

**POST** `http://localhost:8080/produtos`

| Header              | Valor                        |
| ------------------- | ---------------------------- |
| **`Authorization`** | `Bearer <COLE O TOKEN AQUI>` |

```
{
  "nome": "Dipirona 1g",
  "preco": 9.99,
  "validade": "2026-12-31",
  "estoque": 100,
  "laboratorio": "Genérico",
  "categoria": {
    "id": 1 
    // ID da categoria 'Medicamentos' criada no passo anterior
  }
}
```

## 🖼️ Provas de Funcionalidade (Insomnia)

As imagens a seguir comprovam o funcionamento das rotas de CRUD e relacionamento entre as Entidades `Categoria` e `Produto`.

### Lista de Categorias

*Confirma que as categorias foram cadastradas e estão sendo retornadas corretamente.*

![Lista de Categorias](https://ik.imagekit.io/f9incgeso/categoria.JPG?updatedAt=1761592547636)

### Lista de Produtos e Ordenação

*Confirma que os produtos estão sendo listados, incluindo o relacionamento com a categoria, e que a ordenação por preço está funcionando.*

![Lista de Produtos e Ordenação](https://ik.imagekit.io/f9incgeso/todos%20produtos.JPG?updatedAt=1761592547865)


## 🤝 Contribuição

Este repositório é parte de um projeto educacional, mas contribuições são sempre bem-vindas! Caso tenha sugestões, correções ou melhorias, fique à vontade para:

- Criar uma [**issue**](https://www.google.com/search?q=https://github.com/Rayssa-Ferraz/projeto_final_bloco_02_farmacia/issues)
- Enviar um [**pull request**](https://www.google.com/search?q=https://github.com/Rayssa-Ferraz/projeto_final_bloco_02_farmacia/pulls)
- Compartilhar com colegas que estejam aprendendo Java!

## 📞 Contato

Desenvolvido por [**Rayssa**](https://github.com/Rayssa-Ferraz). Para dúvidas, sugestões ou colaborações, entre em contato via GitHub ou abra uma issue