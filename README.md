# LoginSystem

Aplicação desktop de autenticação de usuários desenvolvida em **Java** e **JavaFX**, com persistência em **MySQL** e opção de login com conta Google.

![Proposta visual da tela de login](docs/ui-ux/mockups/V.3.0.png)

<sub>Imagem conceitual da interface; não representa uma captura da versão em execução.</sub>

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
- **Maven** para gerenciamento e execução do projeto

## Como executar

O projeto inclui Maven Wrapper e um script de inicialização para Linux e macOS.

### Requisitos

- JDK 17 ou superior instalado e disponível no `PATH`.
- MySQL Server 8.0.16 ou superior instalado e em execução.
- Comandos `mysql` e `mysqladmin` disponíveis no `PATH`.
- Acesso à internet na primeira execução para baixar as dependências.

### Linux e macOS

Clone o repositório e execute:

```bash
git clone https://github.com/MuriStack/LoginSystem.git
cd LoginSystem
./run.sh
```

Na primeira execução, o script solicita a senha administrativa do MySQL, prepara o banco e a tabela necessários, cria um usuário exclusivo para a aplicação, gera uma senha local e inicia o sistema. A configuração é armazenada em `resources/db.properties`, arquivo ignorado pelo Git.

Nas execuções seguintes, basta utilizar novamente `./run.sh`.

O script não instala nem inicia o servidor MySQL. O serviço precisa estar em execução e permitir autenticação administrativa por senha. Se a instalação local utilizar autenticação por socket, consulte as instruções de configuração manual em [Banco de dados](database/README.md).

### Windows

O arquivo `run.cmd` não realiza a preparação automática do banco. É necessário configurar o MySQL e as propriedades de conexão antes de iniciar a aplicação.

### Execução pelo Maven

Depois de configurar o banco e as propriedades de conexão, também é possível iniciar o projeto com:

```bash
./mvnw javafx:run
```

As variáveis de ambiente `LOGINSYSTEM_DB_URL`, `LOGINSYSTEM_DB_USER` e `LOGINSYSTEM_DB_PASSWORD`, quando definidas, prevalecem sobre os valores do arquivo local.

## Login com Google

A autenticação local funciona sem qualquer configuração do Google. Para habilitar o login Google:

1. Crie uma credencial OAuth 2.0 do tipo **Aplicativo para computador (Desktop)** no Google Cloud.
2. Copie `resources/google.properties.example` para `resources/google.properties`.
3. Informe o Client ID e o Client Secret da sua credencial.
4. Configure as contas de teste na tela de consentimento, quando necessário.

O fluxo utiliza OAuth 2.0 com PKCE e abre o navegador padrão para autenticação. As credenciais reais devem permanecer no arquivo local `resources/google.properties`, que é ignorado pelo Git.

Contas Google são registradas na tabela `usuarios` com o provedor e o identificador da conta. O sistema não associa automaticamente uma conta Google a uma conta local já existente com o mesmo e-mail.

## Estrutura do projeto

```text
LoginSystem/
├── database/
│   ├── DER/
│   ├── DL/
│   ├── scripts/
│   └── README.md
├── docs/
│   ├── diagrams/
│   ├── ui-ux/
│   └── uml/
├── lib/
├── resources/
├── src/
├── .gitignore
├── LICENSE
├── pom.xml
├── run.sh
└── run.cmd
```

## Documentação

- [Banco de dados e configuração](database/README.md)
- [Arquitetura e fluxo de autenticação](docs/diagrams/README.md)
- [Relações entre os componentes](docs/uml/README.md)
- [Interface e propostas visuais](docs/ui-ux/README.md)

## Segurança

- Não versione senhas, tokens, Client Secrets ou arquivos locais de configuração.
- Não compartilhe `resources/db.properties` nem `resources/google.properties`.
- Utilize credenciais próprias ao configurar a autenticação Google.

## Licença

Este projeto está disponível sob a [licença MIT](LICENSE).
