# Alterações do projeto de corridas

## Em desenvolvimento — 7 de dezembro de 2026

- Preparada migração do Fleetbase para PHP 8.4 em uma branch de teste. O Docker passa a usar a imagem FrankenPHP 1.13.2 com PHP 8.4; o CI da API e as migrações MySQL também passam a usar PHP 8.4.
- O manifesto da API aponta temporariamente para os forks corrigidos de Core API e Storefront, pois ambos exigiam APN 5.x. Os manifests do FleetOps e Core API usam a mesma referência durante a validação.
- Adicionado workflow de resolução e auditoria para propor um novo `api/composer.lock` como artefato de CI. O `api/composer.lock` foi atualizado com o conjunto APN 6.5, Pushok 0.19.1 e JWT 4.3.1. A resolução e `composer audit --locked` passaram no CI 47935389188; nenhum deploy ou migração de produção ocorreu.
- Antes de mesclar: conferir os CIs de instalação e API iniciados após o novo lock, atualizar o lock de extensões se necessário, testar migrações MySQL 8.0/8.4, notificações APNs e imagem Docker. O fluxo de corridas permanece em desenvolvimento.
