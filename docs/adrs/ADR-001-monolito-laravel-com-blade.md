# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relações:** nenhuma declarada por esta ADR (a [ADR-007](ADR-007-api-rest-versionada-na-url.md) é que declara dependência desta)

## Contexto e problema

Em abril de 2019 a Horalis precisava colocar um MVP de agendamento em produção para três clínicas parceiras em **três meses** (prazo "inegociável", porque a mensalidade das parceiras começava a contar em julho). O time era de duas pessoas desenvolvedoras. As telas do MVP eram formulários e listagens (agenda, cadastro de pacientes, marcação). Era preciso escolher a stack e a forma de construir o sistema.

## Fatores de decisão

- Prazo de três meses, sem espaço para curva de aprendizado.
- Domínio do time: Rafael e Juliana já tinham entregado projetos em PHP/Laravel.
- Evitar manter dois projetos (API + front-end) com duas pessoas.
- Interface sem necessidade de alta interatividade.

## Opções consideradas

1. **Monólito PHP/Laravel com views Blade renderizadas no servidor, sem front-end separado.**
2. **Back-end em Node.js com SPA em React.**

## Decisão

Opção 1: um monólito Laravel com as telas em Blade, sem build de JavaScript. No dia anterior à reunião o projeto já tinha sido criado em Laravel 5.8 (`c5c258b`), e logo depois o scaffolding de front-end do skeleton (Vue, Sass, webpack.mix) foi removido "vamos de blade puro" (`92b00f0`).

A opção 2 foi descartada porque ninguém no time tinha experiência real com Node + React e o prazo não comportava a curva de aprendizado. A ata registra que Rafael achava que "pode fazer sentido rever no futuro se houver app ou front mais rico".

## Consequências

### Positivas

- Um único projeto, um único deploy e um único conjunto de testes; o MVP foi ao ar em 2019-07-01 (registro no #arquitetura).
- Reaproveitamento do que o Laravel oferece pronto (autenticação, filas, agendador, migrations), o que barateou decisões posteriores como a fila de lembretes ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Quando o app do paciente surgiu em 2021, a API pôde morar no mesmo código ([ADR-007](ADR-007-api-rest-versionada-na-url.md)).

### Negativas

- Toda a interface depende de ida e volta ao servidor; não há camada de front-end reutilizável.
- Painel, API e jobs compartilham o mesmo código e o mesmo ciclo de deploy: uma migration ou erro afeta todos os canais ao mesmo tempo (o postmortem de 2022-04-12 mostra painel, app e lembretes falhando juntos).

## Divergências entre fontes

O `docs/ARQUITETURA.md` (julho de 2019) lista como "próximos passos" um app em React Native consumindo **GraphQL** e a separação da agenda em um **microsserviço em 2020**. Nenhum dos dois aconteceu: o histórico mostra que a agenda continua no monólito (por exemplo `app/Agenda/Disponibilidade.php`, de 2025) e que a API de 2021 é REST ([ADR-007](ADR-007-api-rest-versionada-na-url.md)). Esta ADR adota a ata e o código como fonte do que foi decidido; os "próximos passos" do documento são tratados como intenção não realizada (ver a lista de candidatos descartados no [índice](README.md)).

## Evidências

- Commits: `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove front-end do skeleton, "vamos de blade puro"), `5a498bb` (layout base do painel em Blade).
- Arquivos: `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `routes/web.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, motivos e alternativa descartada); `contexto/slack/arquitetura.md` (2019-07-01, MVP no ar).
