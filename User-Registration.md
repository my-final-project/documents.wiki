## Cadastro de Usuário

### Descrição

O cadastro de usuário é um processo essencial em nossa aplicação. Ele envolve a criação de um novo usuário no sistema, garantindo que todas as informações fornecidas sejam válidas, que a senha seja adequadamente criptografada antes de ser armazenada, e que o usuário receba um e-mail de boas-vindas após a conclusão bem-sucedida do cadastro.

### Endpoints

**URL:** `/api/users`  
**Método:** `POST`  
**Descrição:** Endpoint para cadastro de novos usuários.

### Request Payload

O payload da requisição deve seguir o formato abaixo:

```json
{
  "name": "Nome do Usuário",
  "email": "usuario@example.com",
  "password": "SenhaSegura123!",
  "confirmPassword": "SenhaSegura123!",
  "cpf": "123.456.789-00",
  "phoneNumber": "+5511999999999"
}
```

### Response Payload

A resposta bem-sucedida do cadastro de usuário retorna um JSON com os dados do usuário criado:

```json
{
  "id": 1,
  "name": "Nome do Usuário",
  "email": "usuario@example.com",
  "cpf": "123.456.789-00",
  "phoneNumber": "+5511999999999",
  "active": true,
  "createdAt": "2024-08-14T10:20:30",
  "updatedAt": "2024-08-14T10:20:30"
}
```

### Validações

1. **Nome Completo:**
   - O nome deve ter entre 3 e 250 caracteres.
   - Deve ser informado e não pode ser vazio.
   
2. **E-mail:**
   - Deve ser um e-mail válido, seguindo o formato padrão (e.g., `usuario@dominio.com`).
   - Deve ser único no sistema, ou seja, não pode já estar cadastrado.

3. **Senha:**
   - Deve ter pelo menos 8 caracteres, incluindo uma letra maiúscula, uma letra minúscula, um número e um caractere especial.
   - Deve ser informado e não pode ser vazio.
   - Será armazenada criptografada no banco de dados utilizando `PasswordEncoder`.

4. **Confirmação de Senha:**
   - Deve ser igual ao campo `senha`. Caso contrário, uma exceção personalizada será lançada.

5. **CPF:**
   - Deve ser informado no formato `000.000.000-00`.
   - Deve ser único no sistema e não pode já estar cadastrado.

6. **Número de Telefone:**
   - Deve conter entre 9 e 14 dígitos numéricos, com o sinal de `+` opcional.

### Tratamento de Exceções

Durante o processo de cadastro de usuário, diferentes situações podem levar à falha na operação. As exceções abaixo são lançadas para indicar essas falhas:

1. **UserAlreadyExistsException (409 Conflict):**
   - Lançada quando o e-mail ou CPF informado já está cadastrado no sistema.

2. **PasswordsDoNotMatchException (400 Bad Request):**
   - Lançada quando a senha e a confirmação da senha não são iguais.

3. **EmailSendingException (500 Internal Server Error):**
   - Lançada quando ocorre uma falha ao enviar o e-mail de boas-vindas para o usuário.

### Criptografia de Senha

Para garantir a segurança, a senha do usuário é criptografada antes de ser salva no banco de dados. Utilizamos o `PasswordEncoder` do Spring Security para esse propósito. A implementação de `UserService` inclui a criptografia da senha conforme mostrado abaixo:

```java
@Service
public class UserService {

    private final UserRepository userRepository;
    private final JavaMailSender mailSender;
    private final UserMapper userMapper;
    private final PasswordEncoder passwordEncoder;

    public UserService(UserRepository userRepository, JavaMailSender mailSender, UserMapper userMapper, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.mailSender = mailSender;
        this.userMapper = userMapper;
        this.passwordEncoder = passwordEncoder;
    }

    public UserResponse registerUser(UserRequest userRequest) {
        // Verificar se a senha e a confirmação são iguais
        if (!userRequest.getPassword().equals(userRequest.getConfirmPassword())) {
            throw new PasswordsDoNotMatchException("A confirmação de senha não corresponde à senha.");
        }

        // Verificar se o e-mail ou CPF já estão cadastrados
        if (userRepository.existsByEmail(userRequest.getEmail()) || userRepository.existsByCpf(userRequest.getCpf())) {
            throw new UserAlreadyExistsException("E-mail ou CPF já cadastrado.");
        }

        // Converter a solicitação para a entidade User
        User user = userMapper.toUser(userRequest);
        user.setPassword(passwordEncoder.encode(userRequest.getPassword())); // Criptografar a senha
        user.setActive(true);

        // Salvar o usuário no banco de dados
        User savedUser = userRepository.save(user);

        // Enviar e-mail de boas-vindas
        sendWelcomeEmail(savedUser);

        // Retornar a resposta como UserResponse
        return userMapper.toUserResponse(savedUser);
    }

    private void sendWelcomeEmail(User user) {
        try {
            SimpleMailMessage message = new SimpleMailMessage();
            message.setTo(user.getEmail());
            message.setSubject("Bem-vindo!");
            message.setText("Olá " + user.getName() + ",\n\nObrigado por se cadastrar!");
            mailSender.send(message);
        } catch (Exception e) {
            throw new EmailSendingException("Falha ao enviar o e-mail de boas-vindas.");
        }
    }
}
```

### Configuração do `PasswordEncoder`

Para que a criptografia de senha funcione corretamente, o `PasswordEncoder` deve ser configurado como um bean na configuração de segurança:

```java
@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### Resumo

- O processo de cadastro de usuário é cuidadosamente validado.
- A senha é criptografada usando `PasswordEncoder`.
- Exceções personalizadas garantem que erros comuns sejam tratados de forma apropriada.
- O usuário recebe um e-mail de boas-vindas após o cadastro bem-sucedido.