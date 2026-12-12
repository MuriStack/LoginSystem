# Banco de dados

[Voltar ao LoginSystem](../README.md)

O LoginSystem utiliza MySQL para armazenar as contas autenticadas por senha ou por uma conta Google.

## Estrutura

- Banco de dados: `loginsystem`
- Tabela principal: `usuarios`
- Engine: InnoDB
- Codificação: `utf8mb4`

O banco é utilizado exclusivamente pela aplicação.

## Modelagem

- [Modelo entidade-relacionamento](DER/README.md)
- [Modelo lógico](DL/README.md)

## Script SQL

O esquema inicial está disponível em [scripts/schema.sql](scripts/schema.sql). Em uma instalação nova, o script `run.sh` prepara automaticamente o banco e a tabela.

Para executar a aplicação sem o script de inicialização, configure as propriedades de conexão em `resources/db.properties`. Consulte também os requisitos e as instruções de execução no [README principal](../README.md).
