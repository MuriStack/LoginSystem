<div align="center">

# 🔐 LoginSystem

**Aplicação desktop de autenticação desenvolvida com Java, JavaFX e MySQL**

Cadastro, login local, controle de sessão e autenticação opcional com Google.

![Java](https://img.shields.io/badge/Java-17%2B-orange?style=flat-square&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-desktop-5382a1?style=flat-square)
![MySQL](https://img.shields.io/badge/banco-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/build-Maven-c71a36?style=flat-square&logo=apachemaven&logoColor=white)
![OAuth](https://img.shields.io/badge/Google-OAuth%202.0-4285F4?style=flat-square&logo=google&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green?style=flat-square)

[Sobre](#-sobre-o-projeto) •
[Funcionalidades](#-funcionalidades) •
[Tecnologias](#-tecnologias) •
[Executar](#-como-executar) •
[Google](#-login-com-google) •
[Segurança](#-segurança-e-configuração) •
[Licença](#-licença)

</div>

---

## 📖 Sobre o projeto

O **LoginSystem** é uma aplicação desktop de autenticação de usuários desenvolvida em **Java** com interface **JavaFX**. O sistema permite criar contas locais, autenticar usuários, manter o controle da sessão e, opcionalmente, entrar com uma conta Google.

Os dados das contas são persistidos em um banco de dados **MySQL**, acessado pela aplicação por meio de JDBC.

## ✨ Funcionalidades

- 📝 Cadastro de contas locais.
- 🔑 Autenticação por nome de usuário e senha.
- 🌐 Login opcional com conta Google.
- 👤 Consulta das informações da sessão autenticada.
- 🚪 Encerramento da sessão e retorno à tela de login.
- 💾 Persistência de usuários em banco de dados MySQL.

## 🛠️ Tecnologias

| Categoria | Tecnologia |
|---|---|
| Linguagem | Java 17+ |
| Interface | JavaFX |
| Banco de dados | MySQL 8.0.16+ |
| Acesso a dados | JDBC / MySQL Connector/J |
| Autenticação externa | OAuth 2.0 com PKCE |
| Build | Maven |

## 🚀 Como executar

### Requisitos

- JDK 17 ou superior.
- Apache Maven instalado e disponível no `PATH`.
- MySQL Server 8.0.16 ou superior instalado e em execução.
- Comandos `mysql` e `mysqladmin` disponíveis no `PATH`.
- Acesso à internet para baixar as dependências do Maven.

### 🐧 Linux — inicialização assistida

Clone o repositório e execute o inicializador:

```bash
git clone https://github.com/MuriStack/LoginSystem.git
cd LoginSystem
chmod +x run.sh
./run.sh
```

Na primeira execução, o script solicita a senha administrativa do MySQL, prepara o banco e a tabela necessários, cria um usuário exclusivo para a aplicação, gera uma senha local e inicia o sistema. A configuração é armazenada em `resources/db.properties`, arquivo ignorado pelo Git.

Nas execuções seguintes, basta executar novamente `./run.sh`.

> O script não instala nem inicia o servidor MySQL. O serviço precisa estar em execução e permitir autenticação administrativa por senha. Se a instalação local utilizar autenticação por socket, configure a conexão manualmente.

### 💻 Execução manual

Depois de configurar o MySQL e as propriedades de conexão, execute na raiz do projeto:

```bash
mvn javafx:run
```

No Windows, também é possível executar esse comando pelo terminal após instalar Java, Maven e MySQL e configurar o banco.

As variáveis de ambiente `LOGINSYSTEM_DB_URL`, `LOGINSYSTEM_DB_USER` e `LOGINSYSTEM_DB_PASSWORD`, quando definidas, prevalecem sobre os valores do arquivo local.

## 🌐 Login com Google

A autenticação local funciona sem qualquer configuração do Google. Para habilitar o login Google:

1. Crie uma credencial OAuth 2.0 do tipo **Aplicativo para computador (Desktop)** no Google Cloud.
2. Copie `resources/google.properties.example` para `resources/google.properties`.
3. Informe o Client ID e o Client Secret da sua credencial.
4. Configure as contas de teste na tela de consentimento, quando necessário.

O fluxo utiliza OAuth 2.0 com PKCE e abre o navegador padrão para autenticação. As credenciais reais devem permanecer no arquivo local `resources/google.properties`, que é ignorado pelo Git.

Contas Google são registradas na tabela `usuarios` com o provedor e o identificador da conta. O sistema não associa automaticamente uma conta Google a uma conta local já existente com o mesmo e-mail.

## 🗄️ Banco de dados

O esquema SQL utilizado pela aplicação está em [database/scripts/schema.sql](database/scripts/schema.sql). Em uma instalação nova, o script `run.sh` prepara o banco automaticamente.

## 🔒 Segurança e configuração

- Não versione senhas, tokens, Client Secrets ou arquivos locais de configuração.
- Não compartilhe `resources/db.properties` nem `resources/google.properties`.
- Utilize credenciais próprias ao configurar a autenticação Google.
- Mantenha os arquivos de configuração com credenciais fora do controle de versão.

## 📄 Licença

Este projeto está disponível sob a **licença MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<div align="center">

Desenvolvido por [@MuriStack](https://github.com/MuriStack)

</div>
