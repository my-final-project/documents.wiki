## Checklist Geral do Projeto PetConnect

### Funcionalidades Implementadas

1. **Autenticação e Autorização:**
   - [x] Login com autenticação Token JWT integrado com backend e frontend.
   - [x] CRUD de Usuário (Backend + Banco de Dados).
   - [x] CRUD de Pet (Backend + Banco de Dados).
   - [x] CRUD de Agenda (Backend + Banco de Dados).
   - [x] Recuperação de senha com envio de e-mail com código (Backend + Banco de Dados).

2. **Frontend:**
   - [x] Tela de Login.
   - [x] Tela de Cadastro de Usuário.
   - [x] Tela 'Esqueci Minha Senha'.

3. **DevOps e Configuração:**
   - [x] Repositório para o Backend.
   - [x] Repositório para o Frontend.
   - [x] Deploy configurado entre GitHub Actions e Azure.

4. **Documentação:**
   - [x] Documentação Swagger OpenAPI.

5. **Tecnologias Utilizadas:**
   - [x] Angular versão 18.
   - [x] Java versão 21.
   - [x] Spring Boot.
   - [x] MySQL.

### Checklist de Funcionalidades a Serem Implementadas

1. **Frontend:**
   - [ ] **Visualização da Agenda de Consultas Veterinárias pelo Administrador:**
     - Interface para visualizar todas as agendas.
     - [ ] Transições suaves.
     - [ ] Mensagens informativas.
     - [ ] Responsivo e acessível em dispositivos móveis.
   
   - [ ] **Gerenciamento da Agenda de Consultas Veterinárias:**
     - Interface para gerenciar agenda de consultas.
     - [ ] Funcionalidades de CRUD.
     - [ ] Internacionalização.
   
   - [ ] **Manutenção da Agenda de Consultas Veterinárias:**
     - Ajuste para evitar horários conflitantes.
     - [ ] Manutenção em agendas separadas.
   
   - [ ] **Manutenção da Agenda de Banho e Tosa:**
     - Ajuste para evitar horários conflitantes.
     - [ ] Manutenção em agendas separadas.
   
   - [ ] **Manutenção de Produtos Disponíveis:**
     - Interface para CRUD de produtos.
     - [ ] Responsivo e acessível.
   
   - [ ] **Permitir Pesquisa de Produtos para o Pet:**
     - Implementar funcionalidade de pesquisa de produtos.
     - [ ] Design responsivo.
   
   - [ ] **Permitir Compra de Produtos para o Pet:**
     - Interface para realizar compra de produtos.
     - [ ] Processo de checkout intuitivo.
   
   - [ ] **Geração de Relatórios Detalhados de Agendamentos e Vendas:**
     - Implementar geração de relatórios com gráficos.
     - [ ] Interface para exibir relatórios detalhados.

2. **Backend:**
   - [ ] **Atualização do Dashboard:**
     - Detalhamento do dashboard para relatórios.
     - [ ] Suporte a gráficos.
   
   - [ ] **Implementação Completa da Agenda de Consultas Veterinárias:**
     - Completar lógica de visualização.
     - [ ] Suporte a autenticação JWT.
   
   - [ ] **Gerenciamento da Agenda de Consultas Veterinárias:**
     - Lógica para gerenciar agendas.
     - [ ] Suporte a autenticação JWT.
   
   - [ ] **Ajustes na Manutenção da Agenda de Consultas Veterinárias:**
     - Ajustar lógica para evitar conflitos.
   
   - [ ] **Ajustes na Manutenção da Agenda de Banho e Tosa:**
     - Ajustar lógica para evitar conflitos.
   
   - [ ] **Manutenção de Produtos Disponíveis:**
     - Implementar CRUD de produtos.
     - [ ] Suporte a autenticação JWT.
   
   - [ ] **Pesquisa de Produtos para o Pet:**
     - Lógica para pesquisa de produtos.
     - [ ] Suporte a autenticação JWT.
   
   - [ ] **Compra de Produtos para o Pet:**
     - Lógica para compra de produtos.
     - [ ] Suporte a autenticação JWT.
   
   - [ ] **Geração de Relatórios Detalhados de Agendamentos e Vendas:**
     - Implementar lógica para relatórios detalhados.
     - [ ] Suporte a gráficos.

3. **DevOps:**
   - [ ] **Atualização do Ambiente de Desenvolvimento:**
     - Atualizar Angular e ferramentas.
     - [ ] Verificar uso do GitHub.
   
   - [ ] **Configuração do Ambiente para Sprint 2:**
     - Preparar ambiente para funcionalidades da Sprint 2.
     - [ ] Configurar upload de imagens ou arquivos.

4. **Banco de Dados:**
   - [ ] **Ajuste nas Tabelas de Agendas:**
     - Atualizar esquema para evitar conflitos e agendas separadas.
   
   - [ ] **Atualização das Tabelas de Produtos:**
     - Atualizar esquema para CRUD de produtos.
   
   - [ ] **Suporte para Pesquisa e Compra de Produtos:**
     - Ajustar esquema para suportar pesquisa e compra.
   
   - [ ] **Suporte para Relatórios Detalhados:**
     - Atualizar esquema para suportar geração de relatórios detalhados.

5. **Engenharia de Software:**
   - [ ] **Documentação de Requisitos Funcionais e Regras de Negócio:**
     - Documentar requisitos e regras usando User Stories ou BDD.
   
   - [ ] **Documentação dos Principais Serviços com UML:**
     - Criar diagramas UML dos principais serviços.
   
   - [ ] **Documentação dos Serviços Backend:**
     - Documentar serviços do backend utilizando OpenAPI.

6. **Tecnologia:**
   - [ ] **Validação do Uso de Tecnologias Adicionais:**
     - Validar uso de tecnologias adicionais não listadas e obter aprovação dos professores.
