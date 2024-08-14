## **Introdução**

O Docker é uma ferramenta poderosa que permite criar, implantar e executar aplicações em contêineres de forma consistente em qualquer ambiente. Este documento visa fornecer uma visão geral do Docker, explicar como ele pode ser utilizado para a execução do projeto atual, e detalhar a estrutura de diretórios do projeto com seus respectivos arquivos Docker.

## Docker

### **O que é Docker?**

Docker é uma plataforma de contêinerização que permite aos desenvolvedores empacotar uma aplicação e todas as suas dependências em um contêiner padronizado. Isso assegura que a aplicação funcione de maneira idêntica em diferentes ambientes, eliminando problemas de configuração e inconsistências que ocorrem frequentemente quando se move software entre desenvolvimento, teste e produção.

### **Estrutura do Projeto**

O projeto está organizado em dois componentes principais: **Frontend** e **Backend**. Cada um desses componentes possui seu próprio Dockerfile para configurar a imagem Docker necessária para a execução. Além disso, o projeto é orquestrado usando um arquivo `docker-compose.yml`, que define como esses dois serviços interagem entre si.

- **docker-compose.yml:** Este arquivo define como os contêineres do frontend e backend serão criados e conectados, além de configurar um banco de dados MySQL como serviço adicional.

- **/frontend/pet-flow-cloud-app/Dockerfile:** Contém as instruções para criar a imagem Docker do frontend Angular, incluindo a instalação do Angular CLI, cópia dos arquivos do projeto e execução da aplicação Angular.

- **/backend/pet-flow-cloud/Dockerfile:** Define a criação da imagem Docker para o backend Java, utilizando a imagem base do Amazon Corretto e copiando o arquivo JAR gerado pela compilação do projeto.

### **Executando a Aplicação com Docker**

Para executar o projeto completo (frontend, backend e banco de dados), siga os passos abaixo:

1. **Certifique-se de ter o Docker e Docker Compose instalados:**
   - No Windows ou macOS, você pode instalar o Docker Desktop.
   - No Linux, instale o Docker Engine e o Docker Compose manualmente.

2. **Navegue até o diretório raiz do projeto onde o arquivo `docker-compose.yml` está localizado.**

3. **Construa e inicie os contêineres:**
   - Execute o comando abaixo para construir as imagens Docker e iniciar todos os contêineres definidos no `docker-compose.yml`:
     ```bash
     docker-compose up -d --build
     ```
   - A flag `-d` faz com que os contêineres sejam executados em segundo plano (detached mode), e `--build` força a reconstrução das imagens Docker.

4. **Acessando os serviços:**
   - **Frontend Angular:** O frontend será acessível através do endereço `http://localhost:4200`.
   - **Backend Java:** O backend estará disponível em `http://localhost:8081`.
   - **Banco de Dados MySQL:** O banco de dados estará disponível na porta `3306`.

5. **Parando os contêineres:**
   - Para parar todos os contêineres, execute:
     ```bash
     docker-compose down
     ```
   - Este comando também remove as redes criadas e os volumes, se configurado.

### **Estrutura de Diretórios:**

```plaintext
/project-root
│
├── docker-compose.yml
│
├── /frontend
│   └── pet-flow-cloud-app
│       ├── Dockerfile
│       ├── package.json
│       ├── package-lock.json
│       └── (outros arquivos do frontend)
│
└── /backend
    └── pet-flow-cloud
        ├── Dockerfile
        ├── target
        │   └── pet-flow-cloud-0.0.1-SNAPSHOT.jar
        └── (outros arquivos do backend)
```

## **Conclusão**

Com a configuração de Docker e Docker Compose, o processo de desenvolvimento e implantação do projeto foi significativamente simplificado. Os contêineres permitem que todos os componentes da aplicação sejam executados de forma coesa e consistente, independentemente do ambiente. Este guia oferece uma visão clara e prática de como iniciar e gerenciar o projeto utilizando Docker, garantindo que a aplicação esteja pronta para ser executada em diferentes contextos, com a confiabilidade necessária.

