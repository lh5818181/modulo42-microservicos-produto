# Microserviço de Produto

## Descrição do Microserviço
Este projeto é um microserviço RESTful para gerenciar informações de produtos, seguindo os princípios da arquitetura de microsserviços. Ele expõe endpoints para realizar operações de CRUD (Create, Read, Update, Delete) em uma entidade `Produto`.

## Tecnologias Utilizadas
* **Java 17**
* **Spring Boot 3.3.3**
* **Spring Data JPA** (para persistência)
* **Maven** (Gerenciador de projetos)
* **Banco de dados H2** (banco de dados em memória)

## Instruções de Execução

1.  **Pré-requisitos:**
    * Java Development Kit (JDK) 17 ou superior.
    * Apache Maven 3.6 ou superior.

2.  **Clonar o Repositório:**
    ```bash
    git clone https://github.com/lh5818181/modulo42-microservicos-produto
    cd microservico-produto
    ```

3.  **Executar a Aplicação:**
    Use o Maven para compilar e rodar a aplicação:
    ```bash
    mvn spring-boot:run
    ```

4.  **Testar os Endpoints:**
    A aplicação rodará em `http://localhost:8080`. Você pode usar ferramentas como cURL ou Postman para testar os endpoints:

    * **Cadastrar Produto (POST):**
        * URL: `http://localhost:8080/produtos`
        * Body (JSON): `{"nome": "Notebook", "preco": 3500.00}`
    * **Listar Produtos (GET):**
        * URL: `http://localhost:8080/produtos`

---
## Contato do Desenvolvedor
* **Nome:** Luis Henrique
* **Email:** lh5818181@gmail.com
* **GitHub:** https://github.com/lh5818181