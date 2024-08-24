## Regras e Validações

### 1. **Usuário**

#### **Campos e Validações**

1. **Nome**
   - **Validação**:
     - Obrigatório.
     - Mínimo de 3 caracteres.
     - Máximo de 150 caracteres.
   - **Mensagens de Erro**:
     - "O nome é obrigatório."
     - "O nome deve ter pelo menos 3 caracteres."
     - "O nome deve ter no máximo 150 caracteres."

2. **Email**
   - **Validação**:
     - Obrigatório.
     - Deve ser um endereço de e-mail válido.
   - **Mensagens de Erro**:
     - "O e-mail é obrigatório."
     - "Insira um endereço de e-mail válido."
     - "O e-mail já está cadastrado." (se houver um erro de conflito de e-mail)

3. **Senha**
   - **Validação**:
     - Obrigatória.
     - Mínimo de 8 caracteres.
     - Deve conter pelo menos uma letra maiúscula.
     - Deve conter pelo menos uma letra minúscula.
     - Deve conter pelo menos um número.
     - Deve conter pelo menos um caractere especial (por exemplo, !@#$%^&*(),.?":{}|<>).
   - **Mensagens de Erro**:
     - "A senha é obrigatória."
     - "A senha deve ter pelo menos 8 caracteres."
     - "A senha deve conter pelo menos uma letra maiúscula, uma letra minúscula, um número e um caractere especial."

4. **Confirmar Senha**
   - **Validação**:
     - Obrigatório.
     - Deve ser igual ao campo Senha.
   - **Mensagens de Erro**:
     - "A confirmação da senha é obrigatória."
     - "As senhas não coincidem."

#### **Mensagens Gerais de Erro**
- "O formulário contém erros. Verifique se todos os campos obrigatórios foram preenchidos corretamente."
- "Erro ao processar a solicitação. Verifique se todos os campos obrigatórios foram preenchidos corretamente."

---

### 2. **Agendamento**

#### **Campos e Validações**

**Observação**: Como não forneceu detalhes específicos sobre o agendamento, aqui estão algumas validações comuns para um formulário de agendamento. Você pode ajustar conforme necessário.

1. **Data e Hora**
   - **Validação**:
     - Obrigatório.
     - Deve ser uma data e hora válidas.
     - Data deve ser no futuro (se aplicável).
   - **Mensagens de Erro**:
     - "Data e hora são obrigatórios."
     - "Data e hora devem ser válidas."
     - "A data e hora devem ser no futuro."

2. **Descrição do Agendamento**
   - **Validação**:
     - Opcional ou obrigatório, conforme necessidade.
     - Máximo de 500 caracteres.
   - **Mensagens de Erro**:
     - "A descrição não pode exceder 500 caracteres."

3. **Localização**
   - **Validação**:
     - Opcional ou obrigatório, conforme necessidade.
     - Máximo de 200 caracteres.
   - **Mensagens de Erro**:
     - "A localização não pode exceder 200 caracteres."

4. **Participantes**
   - **Validação**:
     - Opcional ou obrigatório, conforme necessidade.
     - Deve ser uma lista de e-mails válidos (se aplicável).
   - **Mensagens de Erro**:
     - "Os participantes devem ser e-mails válidos."

#### **Mensagens Gerais de Erro**
- "O formulário de agendamento contém erros. Verifique se todos os campos obrigatórios foram preenchidos corretamente."
- "Erro ao processar o agendamento. Verifique os detalhes e tente novamente."

---

### **Diálogos de Erro**
- **Erro Geral**: "Erro ao processar a solicitação. Verifique se todos os campos obrigatórios foram preenchidos corretamente."
- **Erro de Conflito**: "O e-mail já está cadastrado."
- **Erro de Senha**: "As senhas não coincidem."

Este documento serve como um guia para implementar e validar os campos de Usuário e Agendamento em seu sistema, garantindo que todas as regras e validações sejam claras e consistentes. 