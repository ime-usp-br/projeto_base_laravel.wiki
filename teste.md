```mermaid
sequenceDiagram
    participant User
    participant AppBase as Aplicação Base
    participant SenhaUnica as Sistema Senha Única
    User->>AppBase: Clica em "Login Senha Única"
    AppBase->>SenhaUnica: Redireciona para Autenticação
    SenhaUnica-->>User: Exibe tela de login USP
    User->>SenhaUnica: Informa credenciais
    SenhaUnica-->>AppBase: Retorna com token/código (via Callback)
    AppBase->>SenhaUnica: Valida token/código e obtém dados do usuário
    SenhaUnica-->>AppBase: Retorna dados do usuário
    AppBase-->>User: Loga usuário e redireciona