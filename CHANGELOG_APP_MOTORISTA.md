# Alterações do projeto de corridas

## Em desenvolvimento — 7 de dezembro de 2026

- Preparada migração do Fleetbase para PHP 8.4 em uma branch de teste. O Docker passa a usar a imagem FrankenPHP 1.13.2 com PHP 8.4; o CI da API e as migrações MySQL também passam a usar PHP 8.4.
- O manifesto da API aponta temporariamente para os forks corrigidos de Core API e Storefront, pois ambos exigiam APN 5.x. Os manifests do FleetOps e Core API usam a mesma referência durante a validação.
- Adicionado workflow de resolução e auditoria para propor um novo `api/composer.lock` como artefato de CI. O `api/composer.lock` e os locks das extensões e stacks de produção/QA foram atualizados com o conjunto APN 6.5, Pushok 0.19.1 e JWT 4.3.1. A resolução, `composer audit --locked` e a geração dos locks de extensão passaram nas execuções 47935389188 e 47938607459; nenhum deploy ou migração de produção ocorreu.
- Antes de mesclar: conferir o CI completo de API com os locks sincronizados, testar migrações MySQL 8.0/8.4, notificações APNs e imagem Docker. O fluxo de corridas permanece em desenvolvimento.

## Testes de integração — 7 de dezembro de 2026

- Com o lock inicial seguro, a instalação Docker e a construção da imagem passaram; migrações completas e sandbox passaram no MySQL 8.0 e 8.4. O teste da API interrompeu antes da suíte porque os locks de extensão antigos estavam defasados. Esses locks já foram sincronizados e uma nova execução de API ainda precisa confirmar os testes e a cobertura.
- O Storefront instalou e passou na auditoria, mas sua suíte unitária encontrou falhas de fixture SQLite e expectativas QPay; isso segue bloqueando a publicação da atualização completa.

## Ajustes de CI — 7 de dezembro de 2026

- Coberto por teste o alias Composer exposto às extensões. A execução anterior migrou MySQL 8.0/8.4 e executou a suíte, mas ficou em 99,78% de cobertura (461/462 linhas); a nova execução ainda está em andamento.
- Atualizado `api/composer.lock` com o Core API corrigido na revisão `6653089f`. A geração do lock passou na auditoria (execução 47939984894) e agora é acionada manualmente.

- A API CI 47946778878 concluiu com sucesso: migrações MySQL 8.0/8.4, testes PHP e cobertura integral exigida pelo projeto. A imagem Docker havia passado no teste anterior; ainda falta testar um envio APNs real e resolver a suíte do Storefront antes de publicar.

## CI confirmado — 8 de dezembro de 2026

- Na revisão mais recente, API CI 47947709010, teste de instalação Docker 47947708965, Fleetbase CI 47947709084 e Console CI 47947708959 passaram. A atualização segura do Core API está validada em CI; envio APNs real e suíte Storefront ainda pendentes.

- O Storefront corrigiu suas fixtures SQLite e o PHP CI 47957389690 passou, incluindo cobertura. A cadeia de Composer e seus testes automatizados estão verdes; resta validar envio APNs real e o comportamento integrado dos aplicativos antes de mesclar ou publicar.

## Correção do Countries — 13 de dezembro de 2026

- O manifesto da API aponta para `countries` corrigido, que exige JSON5 3.1. O `api/composer.lock` ainda contém as versões antigas e precisa ser regenerado com Composer, junto dos locks de extensões e stacks, antes de instalar ou publicar. As Actions deste fork não executaram a revisão 8bb92d6d.
- O workflow `Refresh secure core lock` passou a rodar no PR; a execução 49062053778 encontrou novos alertas em Predis 2.x. Atualizado o requisito para `predis/predis ^3.8`; a execução 49062162965 resolveu dependências, passou em `composer audit --locked` e gerou os quatro arquivos de lock. Eles foram incorporados à branch do PR (API, extensões, QA e produção). O lock da API registra JSON5 3.1.1 e Predis 3.8.0. O CI da aplicação com os arquivos incorporados ainda precisa concluir.
