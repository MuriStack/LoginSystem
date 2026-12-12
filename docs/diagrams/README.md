# Arquitetura e fluxo de autenticação

[Voltar ao LoginSystem](../../README.md)

O fluxo abaixo apresenta o caminho principal de autenticação, desde a tela inicial até a criação da sessão do usuário.

```mermaid
flowchart TD
    A["TelaLogin"] --> B{"Forma de entrada"}
    B -->|"Senha"| C["Autenticacao e UsuarioDAO verificam a conta"]
    B -->|"Google"| D["AutenticacaoGoogle abre o navegador"]
    D --> E["Sistema localiza ou cria conta vinculada"]
    C --> F{"Sessão criada?"}
    E --> F
    F -->|"Não"| G["A tela informa a falha"]
    F -->|"Sim"| H["PainelPrincipal apresenta a sessão"]
    H -->|"Sair"| A
```
