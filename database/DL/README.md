# Modelo lógico

[Voltar ao banco de dados](../README.md)

Banco: `loginsystem` · Tabela: `usuarios`

O diagrama apresenta os campos, tipos e restrições utilizados pela tabela de usuários.

![Diagrama do modelo lógico da tabela usuarios](usuarios-DL.png)

A tabela utiliza InnoDB e codificação `utf8mb4`. O identificador é a chave primária; nome de usuário e e-mail são únicos. Contas Google podem possuir senha nula e são identificadas pelo provedor e pelo identificador externo.

[Modelo entidade-relacionamento](../DER/README.md) · [Script SQL](../scripts/schema.sql)
