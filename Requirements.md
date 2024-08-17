## Requisitos Funcionais

1. **Cadastro de Usuário**: Permitir que donos de animais e funcionários do petshop se cadastrem no sistema.  
2. **Login de Usuário**: Implementar autenticação de usuários utilizando JWT.  
3. **Recuperação de Senha**: Permitir que usuários recuperem suas senhas via e-mail.  
4. **Gerenciamento de Perfil**: Permitir que usuários atualizem suas informações pessoais.  
5. **Nível de Acesso**: Diferenciar permissões entre donos de animais e funcionários do petshop.  
6. **Cadastro de Pets**: Permitir que donos de animais cadastrem seus pets no sistema.
7. **Atualização de Informações do Pet**: Permitir que donos atualizem as informações dos seus pets.
8. **Histórico de Serviços**: Manter um histórico dos serviços realizados para cada pet.  
9. **Histórico de Consultas**: Manter um histórico das consultas veterinárias de cada pet.  
10. **Notificação de Vacinação**: Enviar lembretes de vacinação para os donos dos pets.  
11. **Agendamento de Banho**: Permitir que donos agendem banhos para seus pets.  
12. **Agendamento de Tosa**: Permitir que donos agendem tosas para seus pets.
13. **Agendamento de Banho e Tosa**: Permitir que donos agendem serviços combinados de banho e tosa.
14. **Confirmação de Agendamento**: Enviar confirmações de agendamento via e-mail ou SMS. 
15. **Cancelamento de Agendamento**: Permitir que donos cancelem ou reprogramem agendamentos.
16. **Agendamento de Consultas**: Permitir que donos agendem consultas veterinárias. 
17. **Confirmação de Consulta**: Enviar confirmações de consulta via e-mail ou SMS.
18. **Cancelamento de Consulta**: Permitir que donos cancelem ou reprogramem consultas.
19. **Dashboard de Visualização de Gráficos**: Exibir gráficos de serviços realizados, consultas agendadas e outros dados relevantes.
20. **Relatórios**: Gerar relatórios detalhados sobre as atividades do petshop.

## Requisitos Não Funcionais

1. **Interface Gráfica separada do Backend**: O sistema deve possuir uma interface gráfica separada do backend.
2. **CRUD Completo**: O sistema deve implementar operações de CRUD (Create, Read, Update, Delete) para todas as entidades.
3. **Relatório com Gráfico**: O sistema deve gerar relatórios com gráficos para visualização de dados.
4. **Persistência de Dados**: O backend deve persistir dados em um banco de dados MySQL.
5. **Processo Ágil**: O desenvolvimento deve seguir um processo ágil com sprints documentadas.
6. **Uso do GitHub**: O GitHub deve ser utilizado corretamente para controle de versão.

---

### DevOps

1. **Publicação na Nuvem**: O sistema deve estar publicado em um serviço na nuvem (Azure).
2. **Upload de Imagens ou Arquivos**: O sistema deve utilizar serviços para permitir upload de imagens ou arquivos (ex. Firebase Storage, Amazon S3).

### Backend

1. **Autenticação JWT**: O sistema deve possuir autenticação JWT e usuários com diferentes permissões.
2. **Uso Correto de Verbos e Códigos HTTP**: O backend deve utilizar verbos (PUT, DELETE, POST, GET) e códigos HTTP corretos, fornecer mensagens de erro claras e reagir bem mesmo na presença de erro 500.
3. **Cobertura de Testes**: O backend deve possuir cobertura de testes superior a 75%.

### Frontend

1. **Acabamento e Transições Suaves**: O frontend deve ser bem acabado, com transições suaves e mensagens informativas.
2. **Internacionalização**: O frontend deve ser organizado de modo a ser internacionalizado.
3. **Responsividade**: O frontend deve ser responsivo e acessível tanto em computadores quanto em dispositivos móveis, incluindo modo escuro.

### Engenharia de Software

1. **Documentação de Requisitos**: Features (Requisitos Funcionais e Regras de Negócio) ou User Stories devem ser documentados (ex. BDD, casos de uso).
2. **Documentação de Serviços Backend**: Os serviços do backend devem estar corretamente documentados (ex. OpenAPI), de forma descritiva e com exemplos. A documentação deve estar online e disponível.
3. **Documentação UML**: O sistema deve possuir documentação dos principais serviços com UML: diagrama de classes, diagramas de sequência e/ou diagramas de atividades.

### Banco de Dados

1. **Índices e Stored Procedures**: O banco de dados do backend deve possuir índices e stored procedures em consultas complexas.

### Tecnologia

1. **Uso de Tecnologias Adicionais**: O sistema deve fazer uso de alguma outra tecnologia não listada (ex. inteligência artificial, data mining, web sockets, etc.). Valide com os professores.

---






