# Relações entre os componentes

[Voltar à documentação](../README.md)

O diagrama apresenta as principais dependências entre as telas, os serviços de autenticação, a persistência e a sessão do usuário.

```mermaid
classDiagram
    TelaLogin ..> Autenticacao
    TelaLogin ..> AutenticacaoGoogle
    TelaLogin ..> TelaCadastro
    TelaLogin ..> PainelPrincipal
    Autenticacao ..> UsuarioDAO
    UsuarioDAO ..> ConexaoBD
    UsuarioDAO ..> Usuario
    PainelPrincipal --> Sessao
```
