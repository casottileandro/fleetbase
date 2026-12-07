# Alterações do projeto de corridas

## Em desenvolvimento — 7 de dezembro de 2026

- Preparada migração do Fleetbase para PHP 8.4 em uma branch de teste. O Docker passa a usar a imagem FrankenPHP 1.13.2 com PHP 8.4; o CI da API e as migrações MySQL também passam a usar PHP 8.4.
- O manifesto da API aponta temporariamente para o Core API corrigido no fork do proprietário. Os manifests do FleetOps e Core API usam a mesma referência durante a validação.
- Adicionado workflow de resolução e auditoria para propor um novo `api/composer.lock` como artefato de CI. O lock antigo ainda está no repositório; nenhum deploy ou migração de produção ocorreu.
- Antes de mesclar: habilitar Actions no fork, obter e revisar o lock, atualizar o lock de extensões, testar instalação, migrações MySQL 8.0/8.4, notificações APNs e imagem Docker. O fluxo de corridas permanece em desenvolvimento.
