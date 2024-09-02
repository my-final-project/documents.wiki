# Detalhamento das Sprints

### Frontend

**Sprint 1:**

1. **Card: Visualização da Agenda de Consultas Veterinárias pelo Administrador**
   - **Descrição:** Desenvolver a interface para que o Administrador do Petshop visualize todas as agendas de consultas veterinárias. Deve garantir uma experiência gráfica limpa e responsiva, com transições suaves e mensagens informativas.
   - **Prioridade:** Alta
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O sistema possui interface gráfica separada do backend.
     - O frontend é bem acabado, possuindo transições suaves, mensagens informativas e reagindo bem mesmo na presença de erro.
     - O frontend é responsivo e pode ser acessado tanto no computador quanto em um dispositivo móvel, inclusive em modo escuro.

2. **Card: Gerenciamento da Agenda de Consultas Veterinárias**
   - **Descrição:** Implementar a interface para que o Administrador do Petshop possa gerenciar a agenda de consultas veterinárias. Deve incluir funcionalidades de CRUD (Criar, Ler, Atualizar, Excluir) e ser internacionalizado.
   - **Prioridade:** Alta
   - **Estimativa:** 6 dias
   - **Critérios:**
     - O sistema possui interface gráfica separada do backend.
     - O frontend é bem acabado, possuindo transições suaves, mensagens informativas e reagindo bem mesmo na presença de erro.
     - O frontend foi organizado de modo a ser internacionalizado.

3. **Card: Manutenção da Agenda de Consultas Veterinárias**
   - **Descrição:** Ajustar a funcionalidade para manter a agenda de consultas veterinárias, garantindo que não haja horários conflitantes e que sejam mantidas em agendas separadas.
   - **Prioridade:** Média
   - **Estimativa:** 4 dias
   - **Critérios:**
     - O sistema possui interface gráfica separada do backend.
     - O frontend é bem acabado, possuindo transições suaves e mensagens informativas.

4. **Card: Manutenção da Agenda de Banho e Tosa**
   - **Descrição:** Ajustar a funcionalidade para manter a agenda de banho e tosa, garantindo que não haja horários conflitantes e que sejam mantidas em agendas separadas.
   - **Prioridade:** Média
   - **Estimativa:** 4 dias
   - **Critérios:**
     - O sistema possui interface gráfica separada do backend.
     - O frontend é bem acabado, possuindo transições suaves e mensagens informativas.

5. **Card: Manutenção de Produtos Disponíveis**
   - **Descrição:** Desenvolver a interface para manutenção dos produtos disponíveis no sistema, incluindo funcionalidades de CRUD.
   - **Prioridade:** Média
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O sistema possui interface gráfica separada do backend.
     - O frontend é bem acabado, possuindo transições suaves, mensagens informativas e reagindo bem mesmo na presença de erro.
     - O frontend foi organizado de modo a ser internacionalizado.

**Sprint 2:**

6. **Card: Permitir Pesquisa de Produtos para o Pet**
   - **Descrição:** Implementar a funcionalidade de pesquisa de produtos para o Pet no frontend, com um design responsivo e acessível.
   - **Prioridade:** Alta
   - **Estimativa:** 6 dias
   - **Critérios:**
     - O sistema possui interface gráfica separada do backend.
     - O frontend é responsivo e pode ser acessado tanto no computador quanto em um dispositivo móvel, inclusive em modo escuro.

7. **Card: Permitir Compra de Produtos para o Pet**
   - **Descrição:** Desenvolver a interface para que o Cliente possa realizar a compra de produtos para seu Pet, com um processo de checkout intuitivo e claro.
   - **Prioridade:** Alta
   - **Estimativa:** 7 dias
   - **Critérios:**
     - O sistema possui interface gráfica separada do backend.
     - O frontend é bem acabado, possuindo transições suaves, mensagens informativas e reagindo bem mesmo na presença de erro.
     - O frontend é responsivo e pode ser acessado tanto no computador quanto em um dispositivo móvel, inclusive em modo escuro.

8. **Card: Gerar Relatórios Detalhados de Agendamentos e Vendas**
   - **Descrição:** Implementar a interface para que o Administrador possa gerar relatórios detalhados sobre agendamentos de serviços e vendas, incluindo gráficos.
   - **Prioridade:** Média
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O sistema possui interface gráfica separada do backend.
     - O frontend é bem acabado, possuindo transições suaves e mensagens informativas.
     - O frontend é responsivo e pode ser acessado tanto no computador quanto em um dispositivo móvel, inclusive em modo escuro.

### Backend

**Sprint 1:**

1. **Card: Atualização do Dashboard**
   - **Descrição:** Atualizar e detalhar o dashboard para identificação dos relatórios emitidos, com suporte a gráficos e relatórios detalhados.
   - **Prioridade:** Alta
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens de erro claras e reage bem mesmo na presença de erro 500.
     - O backend possui cobertura de testes superior a 75%.
     - Os serviços do backend estão corretamente documentados (ex. OpenAPI), de forma descritiva e com exemplos. A documentação está online e disponível.

2. **Card: Implementação Completa da Agenda de Consultas Veterinárias**
   - **Descrição:** Completar a lógica para visualização de todas as agendas de consultas veterinárias, com persistência em banco de dados e suporte a autenticação JWT.
   - **Prioridade:** Alta
   - **Estimativa:** 6 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend possui autenticação JWT e usuários com diferentes permissões.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens de erro claras e reage bem mesmo na presença de erro 500.
     - O backend possui cobertura de testes superior a 75%.

3. **Card: Gerenciamento da Agenda de Consultas Veterinárias**
   - **Descrição:** Implementar lógica de backend para gerenciar a agenda de consultas veterinárias, incluindo funcionalidades de CRUD e autenticação JWT.
   - **Prioridade:** Alta
   - **Estimativa:** 7 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend possui autenticação JWT e usuários com diferentes permissões.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens de erro claras e reage bem mesmo na presença de erro 500.
     - O backend possui cobertura de testes superior a 75%.

4. **Card: Ajustes na Manutenção da Agenda de Consultas Veterinárias**
   - **Descrição:** Ajustar a lógica para garantir que a agenda de consultas veterinárias bloqueie horários conflitantes e seja mantida em agendas separadas.
   - **Prioridade:** Média
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens de erro claras e reage bem mesmo na presença de erro 500.

5. **Card: Ajustes na Manutenção da Agenda de Banho e Tosa**
   - **Descrição:** Ajustar a lógica para garantir que a agenda de banho e tosa bloqueie horários conflitantes e seja mantida em agendas separadas.
   - **Prioridade:** Média
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens de erro claras e reage bem mesmo na presença de erro 500.

6. **Card: Manutenção de Produtos Disponíveis**
   - **Descrição:** Implementar a lógica para a manutenção dos produtos disponíveis no sistema, incluindo CRUD e autenticação JWT.
   - **Prioridade:** Média
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend possui autenticação JWT e usuários com diferentes permissões.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens de erro claras e reage bem mesmo na presença de erro 500.
     - O backend possui cobertura de testes superior a 75%.

**Sprint 2:**

7. **Card: Pesquisa de Produtos para o Pet**
   - **Descrição:** Implementar a lógica de backend para permitir a pesquisa de produtos para o Pet, com suporte a autenticação JWT e respostas claras para erros.
   - **Prioridade:** Alta
   - **Estimativa:** 6 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend possui autenticação JWT e usuários com diferentes permissões.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens

 de erro claras e reage bem mesmo na presença de erro 500.
     - O backend possui cobertura de testes superior a 75%.

8. **Card: Compra de Produtos para o Pet**
   - **Descrição:** Desenvolver a lógica de backend para permitir a compra de produtos para o Pet, incluindo autenticação JWT e mensagens de erro apropriadas.
   - **Prioridade:** Alta
   - **Estimativa:** 7 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend possui autenticação JWT e usuários com diferentes permissões.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens de erro claras e reage bem mesmo na presença de erro 500.
     - O backend possui cobertura de testes superior a 75%.

9. **Card: Geração de Relatórios Detalhados de Agendamentos e Vendas**
   - **Descrição:** Implementar a lógica para que o Administrador possa gerar relatórios detalhados sobre agendamentos e vendas, incluindo gráficos.
   - **Prioridade:** Média
   - **Estimativa:** 6 dias
   - **Critérios:**
     - O backend persiste dados em um banco de dados.
     - O backend utiliza verbos (Put, Delete, Post, Get) e códigos HTTP corretos, dá mensagens de erro claras e reage bem mesmo na presença de erro 500.
     - O backend possui cobertura de testes superior a 75%.

### DevOps

**Sprint 1:**

1. **Card: Atualização do Ambiente de Desenvolvimento**
   - **Descrição:** Atualizar o ambiente de desenvolvimento, incluindo o Angular e outras ferramentas necessárias para garantir a compatibilidade com o frontend. Verificar uso do GitHub e processo ágil.
   - **Prioridade:** Alta
   - **Estimativa:** 3 dias
   - **Critérios:**
     - O desenvolvimento seguiu um processo ágil e teve suas sprints documentadas.
     - O Github foi corretamente utilizado.

**Sprint 2:**

2. **Card: Configuração do Ambiente para Sprint 2**
   - **Descrição:** Preparar e configurar o ambiente de desenvolvimento para suportar as funcionalidades planejadas para a Sprint 2, incluindo upload de imagens ou arquivos.
   - **Prioridade:** Média
   - **Estimativa:** 2 dias
   - **Critérios:**
     - O sistema está publicado em um serviço na nuvem.
     - O sistema utiliza serviços para permitir upload de imagens ou arquivos (ex. firebase storage, amazon s3).

### Banco de Dados

**Sprint 1:**

1. **Card: Ajuste nas Tabelas de Agendas**
   - **Descrição:** Atualizar o esquema de banco de dados para suportar a manutenção da agenda de consultas veterinárias e banho e tosa, garantindo que não haja horários conflitantes e que sejam mantidas em agendas separadas.
   - **Prioridade:** Alta
   - **Estimativa:** 4 dias
   - **Critérios:**
     - O banco de dados do backend possui índices e stored procedures em consultas complexas.

2. **Card: Atualização das Tabelas de Produtos**
   - **Descrição:** Atualizar as tabelas de produtos disponíveis para suportar a manutenção e gerenciamento dos produtos.
   - **Prioridade:** Média
   - **Estimativa:** 4 dias
   - **Critérios:**
     - O banco de dados do backend possui índices e stored procedures em consultas complexas.

**Sprint 2:**

3. **Card: Suporte para Pesquisa e Compra de Produtos**
   - **Descrição:** Ajustar o esquema de banco de dados para suportar a pesquisa e compra de produtos para o Pet.
   - **Prioridade:** Alta
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O banco de dados do backend possui índices e stored procedures em consultas complexas.

4. **Card: Suporte para Relatórios Detalhados**
   - **Descrição:** Atualizar o esquema de banco de dados para suportar a geração de relatórios detalhados sobre agendamentos e vendas.
   - **Prioridade:** Média
   - **Estimativa:** 5 dias
   - **Critérios:**
     - O banco de dados do backend possui índices e stored procedures em consultas complexas.

### Engenharia de Software

**Sprint 1:**

1. **Card: Documentação de Requisitos Funcionais e Regras de Negócio**
   - **Descrição:** Documentar os requisitos funcionais e regras de negócio usando User Stories ou BDD (Behavior-Driven Development), incluindo casos de uso e critérios de aceitação.
   - **Prioridade:** Alta
   - **Estimativa:** 3 dias
   - **Critérios:**
     - Feature (Requisitos Funcionais e Regras de Negócio) OU User Stories foram documentados (ex. BDD, casos de uso).

2. **Card: Documentação dos Principais Serviços com UML**
   - **Descrição:** Criar e documentar diagramas UML dos principais serviços, incluindo diagrama de classes, diagramas de sequência e/ou diagramas de atividades.
   - **Prioridade:** Média
   - **Estimativa:** 4 dias
   - **Critérios:**
     - O sistema possui documentação dos principais serviços com UML: diagrama de classes, diagramas de sequência e/ou diagramas de atividades.

**Sprint 2:**

3. **Card: Documentação dos Serviços Backend**
   - **Descrição:** Documentar os serviços do backend utilizando OpenAPI, com descrição detalhada e exemplos. Garantir que a documentação esteja online e acessível.
   - **Prioridade:** Alta
   - **Estimativa:** 4 dias
   - **Critérios:**
     - Os serviços do backend estão corretamente documentados (ex. OpenAPI), de forma descritiva e com exemplos. A documentação está online e disponível.

### Tecnologia

1. **Card: Validação do Uso de Tecnologias Adicionais**
   - **Descrição:** Validar se o sistema faz uso de alguma tecnologia adicional não listada, como inteligência artificial, data mining, web sockets, etc., e obter aprovação dos professores.
   - **Prioridade:** Baixa
   - **Estimativa:** 3 dias
   - **Critérios:**
     - O sistema faz uso de alguma outra tecnologia não listada (ex. inteligência artificial, data mining, web sockets, etc.). Valide com os professores.
