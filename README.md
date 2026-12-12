# LoginSystem

Aplicação desktop de autenticação de usuários desenvolvida em **Java** e **JavaFX**, com persistência em **MySQL** e opção de login com conta Google.

## Funcionalidades

- Cadastro de contas locais.
- Autenticação por nome de usuário e senha.
- Autenticação opcional com conta Google.
- Consulta das informações da sessão autenticada.
- Encerramento da sessão e retorno à tela de login.
- Persistência de usuários em banco de dados MySQL.

## Tecnologias

- **Java 17+**
- **JavaFX**
- **MySQL 8.0.16+**
- **JDBC / MySQL Connector/J**
- **OAuth 2.0 com PKCE** para autenticação Google
- **Maven**

## Requisitos

- JDK 17 ou superior.
- Apache Maven instalado e disponível no `PATH`.
- MySQL Server 8.0.16 ou superior instalado e em execução.
- Comandos `mysql` e `mysqladmin` disponíveis no `PATH`.
- Acesso à internet para baixar dependências Maven.

## Execução no Linux

Clone o repositório e execute:

```bash
git clone https://github.com/MuriStack/LoginSystem.git
cd LoginSystem
chmod +x run.sh
./run.sh
```

Na primeira execução, o script solicita a senha administrativa do MySQL, prepara o banco e a tabela necessários, cria um usuário exclusivo para a aplicação, gera uma senha local e inicia o sistema. A configuração é armazenada em `resources/db.properties`, arquivo ignorado pelo Git.

Nas execuções seguintes, basta executar novamente `./run.sh`.

O script não instala nem inicia o servidor MySQL. O serviço precisa estar em execução e permitir autenticação administrativa por senha. Se a instalação local utilizar autenticação por socket, configure a conexão manualmente.

## Execução manual

Depois de configurar o MySQL e as propriedades de conexão, execute na raiz do projeto:

```bash
mvn javafx:run
```

No Windows, também é possível executar esse comando pelo terminal após instalar Java, Maven e MySQL e configurar o banco.

As variáveis de ambiente `LOGINSYSTEM_DB_URL`, `LOGINSYSTEM_DB_USER` e `LOGINSYSTEM_DB_PASSWORD`, quando definidas, prevalecem sobre os valores do arquivo local.

## Login com Google

A autenticação local funciona sem qualquer configuração do Google. Para habilitar o login Google:

1. Crie uma credencial OAuth 2.0 do tipo **Aplicativo para computador (Desktop)** no Google Cloud.
2. Copie `resources/google.properties.example` para `resources/google.properties`.
3. Informe o Client ID e o Client Secret da sua credencial.
4. Configure as contas de teste na tela de consentimento, quando necessário.

O fluxo utiliza OAuth 2.0 com PKCE e abre o navegador padrão para autenticação. As credenciais reais devem permanecer no arquivo local `resources/google.properties`, que é ignorado pelo Git.

Contas Google são registradas na tabela `usuarios` com o provedor e o identificador da conta. O sistema não associa automaticamente uma conta Google a uma conta local já existente com o mesmo e-mail.

## Banco de dados

O esquema SQL utilizado pela aplicação está em [database/scripts/schema.sql](database/scripts/schema.sql). O script `run.sh` prepara o banco automaticamente em uma instalação nova.

## Segurança

- Não versione senhas, tokens, Client Secrets ou arquivos locais de configuração.
- Não compartilhe `resources/db.properties` nem `resources/google.properties`.
- Utilize credenciais próprias ao configurar a autenticação Google.

## Licença

Este projeto está disponível sob a [licença MIT](LICENSE).
