# SAAM Test - Orquestração do Ambiente

Este repositório contém o arquivo `docker-compose.yml` para orquestrar e executar a aplicação completa do teste técnico, que é composta por um front-end em React e um back-end em Spring Boot.

Os códigos-fonte da aplicação residem em seus próprios repositórios:
- **Front-end:** `https://github.com/seu-usuario/saam-test-frontend`
- **Back-end:** `https://github.com/seu-usuario/saam-test-backend`

---

### **Como Executar o Projeto Completo**

Para subir todo o ambiente de desenvolvimento, você só precisa ter o Docker e o Docker Compose instalados.

1.  **Clone este repositório de orquestração:**
    ```bash
    git clone [https://github.com/seu-usuario/saam-test-orchestration.git](https://github.com/seu-usuario/saam-test-orchestration.git)
    ```

2.  **Navegue até a pasta do projeto:**
    ```bash
    cd saam-test-orchestration
    ```

3.  **Execute o Docker Compose:**
    ```bash
    docker-compose up --build
    ```

O Docker Compose irá automaticamente clonar os repositórios do front-end e do back-end, construir as respectivas imagens Docker e iniciar todos os contêineres na ordem correta.

Após a conclusão, a aplicação estará disponível nos seguintes endereços:
- **Front-end:** [http://localhost:5173](http://localhost:5173)
- **Back-end API:** [http://localhost:8080](http://localhost:8080)