# Changelog

Todas as alterações relevantes deste projeto são documentadas neste arquivo.

O formato segue uma adaptação de [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), e o projeto usa versionamento semântico sempre que aplicável.

## [1.3.1] - 2026-12-01

### Adicionado

- Campo `client` para identificar o responsável por equipamentos com acesso SSH.
- Campo **Cliente** obrigatório nos formulários de criação e edição de equipamentos SSH.
- Exibição do cliente associado ao equipamento na listagem administrativa.
- Migração SQLite idempotente para adicionar `client` aos bancos existentes sem reescrever credenciais criptografadas.
- Teste de interface que recusa cadastro SSH sem Cliente.
- Cobertura de persistência e migração do Cliente nos testes de armazenamento.
- Guia de atualização e rollback em `docs/UPGRADING-1.3.1.md`.

### Alterado

- Criação, consulta, resolução e atualização de equipamentos SSH agora preservam o metadado `client`.
- Validação da interface exige Cliente em novos cadastros e em toda edição de equipamento SSH.
- README e política de segurança documentam o uso multi-cliente e o comportamento dos registros legados.
- Versão do pacote e do manifesto de instalação atualizada para `1.3.1`.

### Compatibilidade

- Equipamentos SSH legados continuam visíveis após a migração.
- Registros legados recebem `client = NULL` e devem ser revisados individualmente pela interface.
- Ciphertexts, UUIDs, chaves, alvos de monitoramento e registros offline não são reescritos pela migração.
- O tipo de acesso continua imutável entre `ssh` e `offline`.

### Segurança

- Cliente é metadado operacional; não é tratado como credencial.
- A interface e a CLI continuam sem revelar senhas.
- A atualização não altera TOFU, criptografia AES-256-GCM, SFTP somente leitura ou isolamento de registros offline.
- Backups, bancos, chaves, arquivos de autenticação, `known_hosts` e dados reais de clientes não devem ser adicionados ao Git.

### Validação

- 136 testes automatizados aprovados.
- Ruff aprovado.
- Bandit aprovado.
- Build wheel da versão `1.3.1` concluído.

## [1.3.0]

- Inventário de console local/offline sem credenciais de rede.
- SFTP somente leitura com raiz explícita, validações de caminho e download exclusivo.
- Relay SSH local restrito a loopback.
- Triggers de unicidade entre registros SSH e offline.

## [1.2.0]

- Conector SSH com trust on first use e fixação de chave do host.
- Recusa de mudança posterior da identidade SSH.

## [1.0.0]

- Inventário web autenticado.
- Senhas SSH criptografadas com AES-256-GCM.
- Conector SSH que consome credenciais sem exibi-las.
