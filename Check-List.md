# Checklist Geral do Projeto PetConnect

## Funcionalidades Implementadas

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
   - [x] Tela Reset de Senha.
   - [x] Tela Perfil do Usuário.
   - [x] Tela Listar Usuário (com editar e excluir).
   - [x] Tela de Agendamento (cadastrar).
   - [x] Tela para Visualizar as Agendas.
   - [x] Auth Guard e Interceptors configurados.

3. **DevOps e Configuração:**
   - [x] Repositório para o Backend.
   - [x] Repositório para o Frontend.
   - [x] Deploy configurado entre GitHub Actions e Azure.
   - [x] Docker configurado para o ambiente de desenvolvimento e produção.
   - [x] Integração Contínua e Entrega Contínua (CI/CD) configurada com GitHub Actions e Azure.
   - [x] Azure configurado para deploy.

4. **Documentação:**
   - [x] Documentação Swagger OpenAPI.

5. **Tecnologias Utilizadas:**
   - [x] Angular versão 18.
   - [x] Java versão 21.
   - [x] Spring Boot.
   - [x] MySQL.
   - [x] Deploy configurado entre GitHub Actions e Azure.
   - [x] Azure.
   - [x] Docker.

## Checklist de Funcionalidades a Serem Implementadas

1. **Frontend:**
   - [ ] **Visualização Completa da Agenda de Consultas Veterinárias pelo Administrador:**
     - [ ] Interface para visualizar todas as agendas.
     - [ ] Transições suaves.
     - [ ] Mensagens informativas.
     - [ ] Interface responsiva e acessível em dispositivos móveis.
   
   - [ ] **Gerenciamento da Agenda de Consultas Veterinárias:**
     - [ ] Interface para gerenciar agenda de consultas.
     - [ ] Funcionalidades de CRUD completas.
     - [ ] Suporte à internacionalização.
   
   - [ ] **Manutenção da Agenda de Consultas Veterinárias:**
     - [ ] Ajustar lógica para evitar horários conflitantes.
     - [ ] Manutenção em agendas separadas.
   
   - [ ] **Manutenção da Agenda de Banho e Tosa:**
     - [ ] Ajustar lógica para evitar horários conflitantes.
     - [ ] Manutenção em agendas separadas.
   
   - [ ] **Manutenção de Produtos Disponíveis:**
     - [ ] Interface para CRUD de produtos.
     - [ ] Interface responsiva e acessível.
   
   - [ ] **Permitir Pesquisa de Produtos para o Pet:**
     - [ ] Implementar funcionalidade de pesquisa de produtos.
     - [ ] Design responsivo.
   
   - [ ] **Permitir Compra de Produtos para o Pet:**
     - [ ] Interface para realizar compra de produtos.
     - [ ] Processo de checkout intuitivo.
   
   - [ ] **Geração de Relatórios Detalhados de Agendamentos e Vendas:**
     - [ ] Implementar geração de relatórios com gráficos.
     - [ ] Interface para exibir relatórios detalhados.

2. **Backend:**
   - [ ] **Atualização do Dashboard:**
     - [ ] Detalhamento do dashboard para relatórios.
     - [ ] Suporte a gráficos.
   
   - [ ] **Implementação Completa da Agenda de Consultas Veterinárias:**
     - [ ] Completar lógica de visualização de agendas.
     - [ ] Suporte à autenticação JWT.
   
   - [ ] **Gerenciamento da Agenda de Consultas Veterinárias:**
     - [ ] Implementar lógica completa para gerenciar agendas.
     - [ ] Suporte à autenticação JWT.
   
   - [ ] **Ajustes na Manutenção da Agenda de Consultas Veterinárias:**
     - [ ] Ajustar lógica para evitar conflitos de horários.
   
   - [ ] **Ajustes na Manutenção da Agenda de Banho e Tosa:**
     - [ ] Ajustar lógica para evitar conflitos de horários.
   
   - [ ] **Manutenção de Produtos Disponíveis:**
     - [ ] Implementar CRUD completo de produtos.
     - [ ] Suporte à autenticação JWT.
   
   - [ ] **Pesquisa de Produtos para o Pet:**
     - [ ] Implementar lógica para pesquisa de produtos.
     - [ ] Suporte à autenticação JWT.
   
   - [ ] **Compra de Produtos para o Pet:**
     - [ ] Implementar lógica para compra de produtos.
     - [ ] Suporte à autenticação JWT.
   
   - [ ] **Geração de Relatórios Detalhados de Agendamentos e Vendas:**
     - [ ] Implementar lógica para relatórios detalhados.
     - [ ] Suporte a gráficos.

3. **DevOps:**
   - [ ] **Atualização do Ambiente de Desenvolvimento:**
     - [ ] Atualizar Angular e outras ferramentas conforme necessário.
     - [ ] Verificar e ajustar o uso do GitHub conforme as melhores práticas.
   
   - [ ] **Configuração do Ambiente para Sprint 2:**
     - [ ] Preparar ambiente para novas funcionalidades da Sprint 2.
     - [ ] Configurar serviços para upload de imagens ou arquivos (ex. Firebase Storage, Amazon S3).

4. **Banco de Dados:**
   - [ ] **Ajuste nas Tabelas de Agendas:**
     - [ ] Atualizar esquema para evitar conflitos e separar agendas.
   
   - [ ] **Atualização das Tabelas de Produtos:**
     - [ ] Atualizar esquema para suportar CRUD de produtos.
   
   - [ ] **Suporte para Pesquisa e Compra de Produtos:**
     - [ ] Ajustar esquema para suportar pesquisa e compra de produtos.
   
   - [ ] **Suporte para Relatórios Detalhados:**
     - [ ] Atualizar esquema para suportar geração de relatórios detalhados.

5. **Engenharia de Software:**
   - [ ] **Documentação de Requisitos Funcionais e Regras de Negócio:**
     - [ ] Documentar requisitos e regras usando User Stories ou BDD.
   
   - [ ] **Documentação dos Principais Serviços com UML:**
     - [ ] Criar diagramas UML dos principais serviços.
   
   - [ ] **Documentação dos Serviços Backend:**
     - [ ] Documentar serviços do backend utilizando OpenAPI e mantê-los disponíveis online.

6. **Tecnologia:**
   - [ ] **Validação do Uso de Tecnologias Adicionais:**
     - [ ] Validar o uso de tecnologias adicionais não listadas (ex. IA, Data Mining) e obter aprovação dos professores.
