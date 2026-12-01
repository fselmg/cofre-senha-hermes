# Atualização para 1.3.1 — Cliente em equipamentos SSH

Este guia descreve a atualização de uma instalação existente para a versão `1.3.1`, que adiciona o metadado **Cliente** aos equipamentos SSH.

Não registre neste documento nomes reais de clientes, endereços internos, usuários, senhas, caminhos de backups de produção ou qualquer saída que identifique o inventário real.

## Objetivo

A versão `1.3.1` permite operar um inventário multi-cliente sem depender do nome do equipamento para descobrir seu responsável. O campo `client` passa a existir tanto em registros offline quanto em registros SSH.

## Comportamento esperado

- Novos equipamentos SSH exigem Cliente.
- Toda edição de equipamento SSH exige o preenchimento de Cliente.
- Equipamentos legados continuam listados, mas aparecem sem Cliente até serem revisados.
- A CLI `equipment-registry list` inclui `client` sem revelar a senha.
- A listagem web mostra o Cliente quando preenchido.

## Migração de dados

Durante `Registry.initialize()`, a aplicação consulta as colunas existentes da tabela `equipment`. Se `client` não existir, executa uma migração idempotente equivalente a:

```sql
ALTER TABLE equipment ADD COLUMN client TEXT;
```

A coluna é inicialmente anulável para preservar compatibilidade com registros legados. A obrigatoriedade é aplicada pela interface em novos cadastros e edições.

A migração não:

- descriptografa ou regrava senhas;
- altera UUIDs;
- altera `known_hosts`;
- altera registros offline;
- altera alvos de monitoramento;
- preenche automaticamente nomes de clientes.

## Preparação obrigatória

1. Confirme a instalação e o diretório de dados realmente utilizados pelo serviço.
2. Crie um backup consistente com o comando integrado; não copie apenas o SQLite quando WAL estiver ativo.
3. Armazene o backup em destino novo, privado e fora do repositório Git.
4. Execute os testes da versão que será instalada.
5. Planeje uma indisponibilidade curta da interface web para reiniciar o processo.

Exemplo genérico de backup:

```bash
equipment-registry backup --output "$HOME/backups/cofre-pre-1.3.1-$(date +%Y%m%d)"
```

O diretório contém material suficiente para recuperar credenciais. Use permissões restritas e armazenamento criptografado.

## Validação antes da instalação

```bash
uv sync --frozen --extra dev
uv run pytest -q
uv run ruff check .
uv run bandit -q -r src scripts
uv build
```

Resultado validado para esta versão:

- 136 testes aprovados;
- Ruff aprovado;
- Bandit aprovado;
- wheel `1.3.1` construído.

## Instalação padrão

O instalador padrão usa uma cópia do pacote via `uv tool install`, não uma instalação editável. Em uma instalação padrão de usuário:

```bash
uv tool install --force .
systemctl --user restart cofre-senhas-hermes.service
```

Não execute esses comandos cegamente em instalações personalizadas. Primeiro confirme `ExecStart`, usuário do serviço, diretório do pacote e diretório de dados. Serviços de sistema podem usar caminhos e usuários diferentes do exemplo acima.

Não é necessário executar `scripts/install.py` apenas para atualizar o pacote. Esse script também gerencia skill e política do Hermes.

## Verificação após a atualização

1. Confirme o serviço ativo.
2. Consulte `/health` no endereço local configurado.
3. Confirme que a interface de edição SSH mostra o campo Cliente.
4. Edite um registro de teste ou um registro legado autorizado e grave um Cliente não sensível.
5. Confirme `client` em `equipment-registry list`.
6. Verifique que a senha não aparece na interface, na CLI ou em logs.

Exemplo para a instalação padrão:

```bash
systemctl --user status cofre-senhas-hermes.service
curl --fail http://127.0.0.1:8787/health
equipment-registry list
```

O health check esperado é:

```json
{"database":"ok","status":"ok"}
```

## Revisão dos registros legados

Revise cada registro SSH individualmente pela interface autenticada:

1. Abra **Editar**.
2. Preencha **Cliente**.
3. Deixe a senha em branco para manter a credencial atual.
4. Salve.
5. Confirme o metadado pela listagem.

Não automatize o preenchimento com base apenas no nome, IP, histórico de chat ou memória. O responsável deve ser confirmado pelo operador.

## Rollback

A coluna `client` é aditiva e versões antigas podem ignorá-la. Mesmo assim, um rollback deve ser tratado como mudança operacional:

1. Interrompa novas edições.
2. Confirme o backup consistente criado antes da atualização.
3. Reinstale a versão anterior do pacote na mesma localização.
4. Reinicie somente o serviço do cofre.
5. Valide `/health`, login e listagem.
6. Restaure o backup apenas se houver corrupção ou necessidade real de voltar os dados; não restaure automaticamente só porque o pacote foi revertido.

Não remova a coluna manualmente e não recrie a tabela SSH. Isso aumenta o risco de afetar ciphertexts e integridade do inventário.

## Segurança e privacidade

Nunca publique no repositório:

- `equipment.db`, arquivos WAL ou SHM;
- `encryption.key`, `session.key`, `auth.json` ou `known_hosts`;
- `.env`, backups ou logs de produção;
- nomes reais de clientes, IPs internos ou usuários operacionais em exemplos;
- senhas, tokens ou chaves privadas.

Use nomes e endereços reservados em documentação e testes, como `Cliente Exemplo`, `192.0.2.10` e `example.test`.
