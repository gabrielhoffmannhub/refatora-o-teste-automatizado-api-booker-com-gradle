# Refatoração do teste Automatizado da API Restful Booker com gradle

## Sobre o projeto

Este projeto contém testes automatizados para a API pública do site [Restful Booker](https://restful-booker.herokuapp.com/), que simula um sistema de reservas de hotéis.

## Tecnologias usadas

- **Java**: linguagem usada para escrever os testes.  
- **RestAssured**: biblioteca para facilitar o teste de APIs REST.  
- **JUnit 5**: framework para organizar e executar os testes.   
- **Gradle**: ferramenta para gerenciar dependências e executar o projeto.

## Pré-requisitos para rodar os testes

Para rodar os testes no seu computador, você precisa ter instalado:

- **Java JDK 11 ou superior**  
  [Como instalar Java](https://www.oracle.com/java/technologies/javase-downloads.html)

- **Gradle**  
  [Como instalar Gradle](https://gradle.org/install/?)

- **Internet ativa** (para acessar a API durante os testes)

- **IDE (opcional)**, como IntelliJ IDEA ou Eclipse, para abrir e editar o projeto.

## Como rodar os testes

1. Clone o repositório no seu computador:  
   ```bash
   git clone https://github.com/gabrielhoffmannhub/refatoracao-teste-automatizado-api-booker-com-gradle.git

2. Navegue até a pasta do projeto:
   ```bash
   cd refatoracao-teste-automatizado-api-booker-com-gradle

3. Execute os testes usando Maven:
   ```bash
   ./gradlew test
   
4. Os relatórios de teste serão gerados em:
   ```bash
   build/reports/tests/test/index.html
   
## O que está sendo testado
- Se a API está ativa (ping)

- Autenticação com usuário e senha

- Criação, atualização e exclusão de reservas

- Comportamento da API em casos de erro (credenciais inválidas, dados incompletos, etc)
