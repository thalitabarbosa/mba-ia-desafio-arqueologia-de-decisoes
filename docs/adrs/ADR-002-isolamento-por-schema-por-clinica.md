# ADR-002: Isolamento dos dados com um schema do PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO), por orientação do advogado da empresa
- **Relações:** superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra. Era preciso escolher o modelo de multi-tenancy do banco PostgreSQL.

## Fatores de decisão

- Risco jurídico de vazamento de dados sensíveis entre clínicas.
- Uma consulta sem filtro não deveria ser capaz de enxergar dados de outra clínica.

## Opções consideradas

1. **Um schema por clínica (`clinica_<slug>`) no mesmo banco**, com as mesmas tabelas em cada schema e o `search_path` ajustado por requisição.
2. **Banco único com coluna `clinica_id` em cada tabela**, filtrando nas consultas.

## Decisão

Opção 1. O schema `public` guarda só `tenants` e `users`; cada clínica tem seu schema com profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos. O middleware `DefinirSchemaTenant` ajusta o `search_path` para o schema da clínica do usuário logado; as migrations das tabelas da clínica ficam em `database/migrations/tenant` e são aplicadas schema a schema pelo comando `tenants:migrate`; clínicas novas são criadas por `tenants:criar`.

A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica".

## Consequências

### Positivas

- Isolamento físico por schema: uma consulta esquecida não enxerga outra clínica.
- Proteção que, nas palavras da DPO em 2022, vinha "de graça" pela separação.

### Negativas

- A ata já anotava o custo: era preciso um mecanismo para migrar todos os schemas e criar schemas novos.
- O tempo de cada migration cresce linearmente com o número de clínicas e o deploy passa por um estado misto. Em 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, com erro 500 para as clínicas ainda não migradas (postmortem). Esse problema motivou a substituição por [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md).
- Toda tabela nova da clínica precisava ir para a pasta de migrations de tenant; colocar na pasta errada quebrava as telas (`docs/ARQUITETURA.md`).
- Decisões posteriores tiveram que contornar o modelo: a fila não usou o driver `database` em parte pela dúvida de "em qual schema essa tabela ficaria" ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)), e os tokens da API ficaram no schema da clínica, exigindo que o app enviasse o slug da clínica ([ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md)).

## Evidências

- Commits: `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica e `search_path` no middleware), `797ec44` (comando `tenants:migrate`), `47031f4` (comando `tenants:criar`), `d2bbdab` (tempo por schema no log, ação do postmortem), `827b1b7` (remoção do modelo, ver ADR-013).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/tenant/2019_05_28_104000_create_bloqueios_table.php`, `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3); `contexto/slack/arquitetura.md` (2019-05-14, `search_path` e `tenants:migrate` funcionando); `docs/postmortems/2022-04-12-deploy-travado.md`.
