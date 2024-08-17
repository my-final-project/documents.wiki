## Logs Utilizados na Aplicação

Na aplicação, os logs desempenham um papel crucial no monitoramento, depuração e auditoria do sistema. Eles são utilizados para registrar eventos significativos durante a execução da aplicação, facilitando a identificação de problemas e o entendimento do comportamento do sistema. Aqui estão os principais tipos de logs utilizados:

### 1. **Log de Informações (`INFO`)**
   - **Objetivo**: Registrar eventos normais e importantes no fluxo de execução da aplicação. São usados para acompanhar o progresso de operações bem-sucedidas e fornecer um histórico de atividades do sistema.
   - **Exemplos na Aplicação**:
     - Registro de criação, atualização, ou exclusão de um pet.
     - Monitoramento de requisições recebidas, como buscas e filtragens.

### 2. **Log de Depuração (`DEBUG`)**
   - **Objetivo**: Fornecer informações detalhadas durante o desenvolvimento ou depuração do sistema. Logs de depuração ajudam a entender o fluxo interno do código, como os valores de variáveis e o caminho seguido pela execução.
   - **Exemplo na Aplicação**:
     - Detalhamento dos parâmetros recebidos em uma requisição para analisar como estão sendo processados.

### 3. **Log de Erro (`ERROR`)**
   - **Objetivo**: Registrar falhas e exceções que ocorrem durante a execução do sistema. Estes logs são cruciais para identificar problemas que precisam ser corrigidos e garantir que o sistema esteja funcionando conforme esperado.
   - **Exemplos na Aplicação**:
     - Registro de tentativas de acesso a pets que não existem, gerando exceções.
     - Falhas em operações de banco de dados ou serviços externos.

### 4. **Log de Advertência (`WARN`)**

- **Objetivo**: Indicar situações inesperadas que não interrompem o funcionamento da aplicação, mas que podem requerer atenção. Logs de advertência servem como alertas para possíveis problemas futuros.  
- **Exemplos na Aplicação**:  
  - Notificação sobre valores de parâmetros que estão fora dos limites esperados, mas que ainda permitem a continuidade da operação.  
  - Alertas sobre operações que podem causar inconsistências no futuro, como a utilização de uma API depreciada.  

### Considerações Finais

- **Níveis de Log**: A configuração dos níveis de log deve ser adequada ao ambiente em que a aplicação está rodando. Em ambientes de produção, normalmente, se usa níveis `INFO` e `ERROR` para reduzir o volume de logs e focar em eventos importantes e erros. Já em ambientes de desenvolvimento, o nível `DEBUG` pode ser habilitado para fornecer detalhes completos sobre a execução.

- **Segurança e Performance**: É fundamental garantir que os logs não contenham informações sensíveis e que sejam gerados de forma eficiente para não comprometer a performance do sistema.
