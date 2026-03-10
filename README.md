#  FórumHub - API REST

Este é o desafio final da trilha de Back-end (Java e Spring Boot) da plataforma Alura. O projeto consiste em uma API RESTful para um fórum de discussões, onde os usuários podem criar, listar, detalhar, atualizar e excluir tópicos. O grande diferencial desta aplicação é a implementação de segurança e controle de acesso utilizando Spring Security e tokens JWT.

##  Funcionalidades

A API atende aos seguintes requisitos do desafio:
- **Autenticação de Usuários:** Endpoint de login (`/login`) que recebe credenciais e devolve um token JWT (Stateless).
- **Controle de Acesso:** Filtro de segurança que intercepta todas as requisições (exceto login) para validar a autenticidade do token JWT enviado no cabeçalho `Authorization`.
- **CRUD de Tópicos (`/topicos`):**
  - `POST`: Criação de um novo tópico (apenas usuários autenticados).
  - `GET`: Listagem paginada e detalhamento de tópicos.
  - `PUT`: Atualização de informações de um tópico existente.
  - `DELETE`: Exclusão de um tópico.

## Tecnologias Utilizadas

- **Java 17**
- **Spring Boot 4** (Web, DevTools)
- **Spring Data JPA** (Mapeamento ORM)
- **Spring Security** (Autenticação e Autorização)
- **JWT (java-jwt da Auth0)** (Geração e validação de tokens)
- **PostgreSQL** (Banco de Dados Relacional)
- **Flyway** (Migrations para controle de versão do banco)
- **Lombok** (Redução de código boilerplate)
- **Validation** (Validação de dados de entrada)

##  Como executar o projeto localmente

1. Certifique-se de ter o **Java 17+** e o **PostgreSQL** instalados.
2. Crie um banco de dados no PostgreSQL chamado `forumhub`.
3. Clone este repositório:
   ```bash
   git clone [https://github.com/SEU_USUARIO/forumhub.git](https://github.com/SEU_USUARIO/forumhub.git)

   Configure as variáveis de ambiente na sua IDE para proteger as credenciais. No IntelliJ, adicione:
Properties

SENHA_BANCO=sua_senha_do_postgres
JWT_SECRET=sua_chave_secreta_para_gerar_tokens

Execute a classe ForumhubApplication.

O Flyway executará as migrations automaticamente, criando as tabelas usuarios e topicos, além de inserir um usuário padrão para testes.

Utilize o Postman ou Insomnia para fazer um POST em http://localhost:8080/login com o corpo {"login": "admin@forumhub.com", "senha": "123456"} para obter o token de acesso.
