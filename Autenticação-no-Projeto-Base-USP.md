# Autenticação no Projeto Base USP

O sistema de autenticação do Projeto Base USP é **híbrido**, oferecendo múltiplas maneiras para os usuários acessarem a aplicação, adaptando-se tanto à comunidade USP quanto a possíveis usuários externos.

## Fluxos de Autenticação Disponíveis

### 1. Senha Única USP (OAuth1)

*   **Método Principal para a Comunidade USP:** Este é o fluxo recomendado para alunos, docentes e servidores técnico-administrativos da USP.
*   **Início:** O usuário clica no botão "Login com Senha Única USP" na tela de login (`/login`).
*   **Processo:**
    1.  A aplicação redireciona o usuário para o portal de autenticação da Senha Única USP (gerenciado pelo pacote `uspdev/senhaunica-socialite`).
    2.  O usuário insere suas credenciais USP (Nº USP e senha) no portal da USP.
    3.  Após a autenticação bem-sucedida na USP, o usuário é redirecionado de volta para a aplicação (rota de *callback*, geralmente `/callback` ou conforme configurado).
    4.  A aplicação recebe um token temporário, troca-o por um token de acesso e solicita os dados do usuário (Nº USP, nome, email, vínculos) ao serviço da Senha Única.
    5.  **Criação/Login do Usuário:**
        *   Se o usuário (identificado pelo Nº USP) já existe no banco de dados local da aplicação, ele é simplesmente logado.
        *   Se o usuário não existe localmente, um novo registro é criado na tabela `users` com os dados obtidos (Nº USP, nome, email principal USP).
    6.  **Atribuição de Permissões (via `uspdev/senhaunica-socialite`):** No momento do login/criação, o pacote automaticamente atribui:
        *   **Permissões Hierárquicas:** `admin`, `manager`, `user`, etc., baseado nas listas no `.env` (`SENHAUNICA_ADMINS`, `SENHAUNICA_GERENTES`). Se não estiver em nenhuma lista, recebe `user`.
        *   **Permissões de Vínculo:** Permissões baseadas nos vínculos ativos do usuário com a USP (ex: `Docente`, `Servidor`, `Alunogr`, `Alunopos`, etc.). Se o vínculo for de outra unidade, recebe o sufixo `usp` (ex: `Docenteusp`). Permissões de setor e curso/área também podem ser adicionadas (ex: `Docente.ACL`, `Alunogr.8`). Veja a seção [Gerenciamento de Usuários e Papéis](./Gerenciamento-Usuarios-Papeis.md) para detalhes.
    7.  O usuário é redirecionado para a página inicial autenticada (geralmente `/dashboard`).
*   **Verificação de Email:** Usuários autenticados via Senha Única são considerados **verificados automaticamente** (`email_verified_at` é preenchido no primeiro login).

### 2. Login Local (Email/Senha)

*   **Usuários-Alvo:**
    *   Usuários **externos** à USP que se registraram através do formulário da aplicação.
    *   Usuários da **comunidade USP** que optaram por definir uma senha local específica para esta aplicação através do fluxo "Definir Senha Local USP".
*   **Processo:** Utiliza o formulário padrão de login (`/login`) onde o usuário insere seu **email** e a **senha local** definida.
*   **Verificação:** A aplicação verifica as credenciais (email e hash da senha) no banco de dados local (`users` table).

### 3. Registro de Novos Usuários (`/register`)

*   **Propósito:** Permite que novos usuários (USP ou externos) criem uma conta localmente na aplicação.
*   **Processo:**
    1.  O usuário acessa o formulário em `/register`.
    2.  Preenche os campos: Nome Completo, Email, Senha, Confirmação de Senha.
    3.  Seleciona o **Tipo de Usuário**:
        *   **Externo:** Nenhuma validação adicional de email ou Nº USP é feita neste ponto. O campo Nº USP (CodPes) não é exibido ou é opcional/ignorado.
        *   **Comunidade USP:**
            *   O campo **Email** DEVE terminar com `@usp.br` (validação aplicada).
            *   O campo **Número USP (CodPes)** torna-se **obrigatório** e deve ser um número único.
    4.  Após submeter o formulário:
        *   Um novo registro é criado na tabela `users`.
        *   O papel (role) apropriado é atribuído via `spatie/laravel-permission`:
            *   `usp_user` se o tipo for "Comunidade USP" e CodPes foi fornecido.
            *   `external_user` se o tipo for "Externo".
        *   Um evento `Registered` é disparado.
        *   O usuário é **logado automaticamente**.
        *   O usuário é **redirecionado** para a tela de aviso de verificação de email (`/verify-email`).
*   **Importante:** Contas criadas via formulário de registro **requerem verificação de email**, independentemente do tipo (USP ou Externo).

### 4. Definir Senha Local USP

*   **Propósito:** Permite que usuários da comunidade USP, que normalmente usam a Senha Única, criem uma senha específica para esta aplicação, possibilitando o login via formulário local (Email/Senha). Útil caso o sistema Senha Única esteja indisponível ou por preferência do usuário.
*   **Processo:**
    1.  O usuário USP acessa a página `/request-local-password`.
    2.  Insere seu email institucional (`@usp.br`).
    3.  A aplicação verifica se o email pertence a um usuário USP válido no sistema (com `codpes` registrado e papel `usp_user`).
    4.  Se válido, uma **notificação** (`App\Notifications\SendLocalPasswordLink`) é enviada para o email do usuário contendo um link **assinado e temporário** (válido por 1 hora, por padrão).
    5.  O usuário clica no link no email e é direcionado para o formulário `/set-local-password` (a rota valida a assinatura do link).
    6.  O usuário define e confirma sua nova senha local.
    7.  A senha é atualizada (hashed) no banco de dados para o usuário correspondente. O campo `email_verified_at` também é preenchido, caso ainda não estivesse.
    8.  O usuário é **logado automaticamente** e redirecionado para a página inicial (`/`).

## Verificação de Email

*   **Obrigatoriedade:** A verificação de email é **mandatória** para todos os usuários que se registram através do formulário (`/register`). Usuários que logam pela primeira vez via Senha Única têm seu email considerado verificado automaticamente.
*   **Implementação:** O model `App\Models\User` implementa a interface `Illuminate\Contracts\Auth\MustVerifyEmail`.
*   **Notificação:** Quando um usuário se registra (ou quando um usuário não verificado solicita), a notificação `App\Notifications\VerifyUserEmail` é enviada.
*   **Link:** O email contém um link assinado e temporário (válido por 60 minutos, por padrão) para a rota `verification.verify`.
*   **Middleware de Proteção Global:** O middleware `App\Http\Middleware\EnsureEmailIsVerifiedGlobally` (aplicado ao grupo `web` em `bootstrap/app.php`) intercepta requisições de usuários autenticados. Se o usuário `MustVerifyEmail` e **não** tiver verificado seu email (`email_verified_at` é nulo), ele será **redirecionado para a rota `verification.notice` (`/verify-email`)**, impedindo o acesso a outras páginas protegidas (exceto as rotas de verificação e logout).
*   **Tela de Aviso (`/verify-email`):** Informa ao usuário que a verificação é necessária e oferece um botão para reenviar o email de verificação (que aciona a rota `verification.send`).
*   **Verificação Efetiva:** Quando o usuário clica no link do email, a rota `verification.verify` é acessada. O Laravel valida a assinatura e, se tudo estiver correto, marca o email do usuário como verificado (preenchendo `email_verified_at` com a data/hora atual) e dispara o evento `Verified`. O usuário é então logado (se não estiver) e redirecionado para a página inicial (`/`) com um parâmetro `?verified=1`.