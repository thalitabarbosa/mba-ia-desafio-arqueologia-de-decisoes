# ADR-007: API REST para o app do paciente, no monólito, com versão na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Marcos Teixeira
- **Relações:** depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em fevereiro de 2021 foi fechado o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então o sistema era todo Blade ([ADR-001](ADR-001-monolito-laravel-com-blade.md)) e não havia API. Um app publicado em loja não pode ser forçado a atualizar: "tem paciente que vai ficar meses com a versão velha instalada".

## Fatores de decisão

- Não quebrar o contrato com versões antigas do app instaladas.
- Facilidade de enxergar a versão no log e de rotear.
- Simplicidade para o app (só a base URL muda).

## Opções consideradas

1. **REST com a versão na URL (/api/v1/...), morando no mesmo monólito em `routes/api.php`.**
2. **REST com a versão em cabeçalho HTTP**, levantada por Marcos como "mais correta".

## Decisão

Opção 1. A API mora no monólito ("a api mora no mesmo monolito, em routes/api.php") e é versionada na URL. Mudanças incompatíveis viram /api/v2, e a `v1` continua viva até os usuários atualizarem. A versão em cabeçalho foi descartada porque "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz); Rafael: "vai de URL. simples".

## Consequências

### Positivas

- /api/v1 em produção em 2021-03-24. Em 2023-08-01 o app 3.0 continuava usando a `v1`, sem precisar de `v2`.
- Upgrades de framework (por exemplo Laravel 10 em 2023) não mudaram nada "pra fora".

### Negativas

- A API compartilha deploy, banco e falhas com o painel: no incidente de 2022-04-12 o app também recebeu erro 500.
- Manter a `v1` estável restringe a evolução: novas capacidades entram como campos opcionais (por exemplo `reagendar_de`, em `09c6423`).

## Divergências entre fontes

O `docs/ARQUITETURA.md` de 2019 previa um app "consumindo uma API GraphQL". A discussão de 2021 no #arquitetura não menciona GraphQL e o código implementa REST. Esta ADR adota o Slack e o código, que são posteriores e mostram o que foi feito; o documento de 2019 registra uma intenção que não se confirmou.

## Evidências

- Commits: `4381c6b` (instala Sanctum e ajusta `routes/api.php`), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `7be0a67` (409 quando o horário já foi ocupado), `09c6423` (reagendamento pelo app).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05, 2023-08-01); `docs/ARQUITETURA.md` (seção "Próximos passos").
