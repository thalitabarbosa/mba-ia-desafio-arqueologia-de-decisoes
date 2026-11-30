# Decisões arquiteturais da Horalis (ADRs)

Porta de entrada das decisões arquiteturais da Horalis de 2019 a 2025, reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR segue o MADR em português, com status, data da decisão, relações, opções consideradas, consequências e evidências (commits, arquivos e rastros). O que as fontes não respondem está marcado como **Needs Input**.

Para o retrato do sistema hoje, veja o [HLD](../HLD.md) e os diagramas [C4](../c4/).

## Linha do tempo

| # | Decisão | Status | Data |
|---|---------|--------|------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-02 |
| [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md) | Isolamento dos dados com um schema do PostgreSQL por clínica | Superseded | 2019-04-02 |
| [ADR-003](ADR-003-hospedagem-em-vps-unica.md) | Hospedagem em uma VPS única | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md) | Lembretes enviados de forma síncrona por comando agendado | Superseded | 2019-06-03 |
| [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) | Fila no Redis com worker dedicado para o envio de lembretes | Accepted | 2020-02-12 |
| [ADR-006](ADR-006-canal-de-lembrete-plugavel-com-sms-twilio.md) | Canal de lembrete plugável, com SMS via Twilio como canal | Accepted | 2020-03-10 |
| [ADR-007](ADR-007-api-rest-versionada-na-url.md) | API REST para o app do paciente, no monólito, com versão na URL | Accepted | 2021-02-17 |
| [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md) | Autenticação do app do paciente com tokens opacos do Laravel Sanctum | Accepted | 2021-02-17 |
| [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) | Migração da VPS para a AWS com serviços gerenciados | Accepted | 2021-06-07 |
| [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Anexos no Amazon S3 com download por URL pré-assinada | Accepted | 2021-08-10 |
| [ADR-011](ADR-011-sessoes-e-cache-no-redis.md) | Sessões (e cache) da aplicação no Redis | Accepted | 2021-08-10 |
| [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md) | Criptografia em nível de campo para CPF e notas clínicas, com hash com chave para busca | Accepted | 2022-05-04 |
| [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com coluna `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 |
| [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) | WhatsApp (Cloud API da Meta) como canal principal dos lembretes, com fallback para SMS | Accepted | 2023-09-12 |

Vigentes hoje: ADR-001, 005, 006 (emendada pela 014), 007, 008, 009, 010, 011, 012, 013 e 014. Substituídas: ADR-002, 003 e 004.

### Linha do tempo por ano

```mermaid
timeline
    title Decisões arquiteturais da Horalis
    2019 : ADR-001 Monólito Laravel + Blade
         : ADR-002 Schema por clínica
         : ADR-003 VPS única
         : ADR-004 Lembretes síncronos no cron
    2020 : ADR-005 Fila Redis + worker
         : ADR-006 Canal plugável + SMS Twilio
    2021 : ADR-007 API REST /api/v1
         : ADR-008 Sanctum
         : ADR-009 Migração para AWS
         : ADR-010 Anexos no S3
         : ADR-011 Sessões e cache no Redis
    2022 : ADR-012 Criptografia de campos
         : ADR-013 Schema único com tenant_id
    2023 : ADR-014 WhatsApp com fallback SMS
```

## Relações entre as ADRs

Uma seta por par de ADRs relacionadas, exatamente como declarado nos metadados de cada ADR. Nós em cinza estão com status Superseded.

```mermaid
flowchart LR
    A001["ADR-001<br/>Monólito Laravel + Blade"]
    A002["ADR-002<br/>Schema por clínica"]
    A003["ADR-003<br/>VPS única"]
    A004["ADR-004<br/>Lembretes síncronos"]
    A005["ADR-005<br/>Fila Redis + worker"]
    A006["ADR-006<br/>Canal plugável + SMS"]
    A007["ADR-007<br/>API REST /api/v1"]
    A008["ADR-008<br/>Sanctum"]
    A009["ADR-009<br/>Migração para AWS"]
    A010["ADR-010<br/>Anexos no S3"]
    A011["ADR-011<br/>Sessões e cache no Redis"]
    A012["ADR-012<br/>Criptografia de campos"]
    A013["ADR-013<br/>Schema único + tenant_id"]
    A014["ADR-014<br/>WhatsApp + fallback SMS"]

    A005 -->|supersedes| A004
    A009 -->|supersedes| A003
    A013 -->|supersedes| A002
    A014 -->|amends| A006
    A007 -->|depends on| A001
    A008 -->|depends on| A007
    A010 -->|depends on| A009
    A011 -->|depends on| A005
    A013 -->|depends on| A012
    A005 -. relates to .- A003
    A010 -. relates to .- A011

    classDef superseded fill:#e5e7eb,stroke:#6b7280,color:#374151
    class A002,A003,A004 superseded
```

| Relação | De | Para |
|---------|----|------|
| supersedes / superseded by | ADR-005 | ADR-004 |
| supersedes / superseded by | ADR-009 | ADR-003 |
| supersedes / superseded by | ADR-013 | ADR-002 |
| amends / amended by | ADR-014 | ADR-006 |
| depends on | ADR-007 | ADR-001 |
| depends on | ADR-008 | ADR-007 |
| depends on | ADR-010 | ADR-009 |
| depends on | ADR-011 | ADR-005 |
| depends on | ADR-013 | ADR-012 |
| relates to (nos dois sentidos) | ADR-005 | ADR-003 |
| relates to (nos dois sentidos) | ADR-010 | ADR-011 |

## Onde estão os Needs Input e as divergências

| ADR | Needs Input | Divergência registrada |
|-----|-------------|------------------------|
| ADR-001 | não | `docs/ARQUITETURA.md` (GraphQL, microsserviço) × ata e código |
| ADR-003 | motivo e alternativas da VPS | não |
| ADR-004 | alternativas ao envio síncrono | não |
| ADR-006 | comparação de provedores de SMS e custo | não |
| ADR-007 | não | `docs/ARQUITETURA.md` (GraphQL) × Slack e código (REST) |
| ADR-009 | motivo, alternativas, data real, decisores e custo da migração | não |
| ADR-010 | alternativas ao S3 | não |
| ADR-011 | alternativas e se o cache no Redis foi decidido | não |
| ADR-013 | por que o `tenant_id` saiu do payload dos jobs | **motivo da unificação**: ata (deploy) × #geral 2023 (economia de RDS), adotada a ata; e ata × código sobre o payload dos jobs |

## Candidatos avaliados que não viraram ADR

Critério usado, a **regra dos 3 Es**: só vira ADR o que é **estrutural** (molda a estrutura do sistema e é caro de reverter), **evidente** (as fontes mostram que houve uma escolha deliberada, e não um efeito colateral ou detalhe de implementação) e **estável** (vigorou como decisão, e não como experimento, ajuste passageiro ou intenção que nunca saiu do papel). Basta falhar em um dos três para ficar de fora.

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| Busca de pacientes com Laravel Scout + Meilisearch (POC) | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Não é estável.** Foi um teste com prazo combinado ("é teste. duas semanas e a gente decide") e os três commits foram revertidos; nada disso existe no HEAD. Não houve decisão de adotar nem de proibir a tecnologia, só um experimento que "não compensou" para o volume atual. Registrar como ADR (mesmo Rejected) daria peso de decisão a um experimento. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não é estrutural.** Ferramenta de formatação de código: não muda componentes, dados nem integrações, e pode ser trocada sem impacto no sistema. |
| Upgrades de Laravel/PHP e de versões de Postgres/Redis | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `ea99585`, `3962b4f`, `c83bd4a`; `contexto/slack/arquitetura.md` (2023-07-05) | **Não é estrutural nem evidente como escolha.** Manutenção dentro da stack já decidida (ADR-001); nenhuma fonte mostra alternativa avaliada ("nada, só dependência"). |
| Ajuste de timeout, tentativas e backoff do job de lembrete | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não é estrutural.** Parâmetro operacional da fila já decidida (ADR-005), corrigido depois de um incidente; foi registrado como consequência na ADR-005. |
| API passa a identificar a clínica pelo dono do token | `9356b12` | **Não é evidente como decisão nova.** A ata de 2022-05-20 (ADR-013) já previa identificar a clínica "do token, na API"; o commit corrige a implementação de `827b1b7`, que usava o cabeçalho `X-Clinica`. Está registrado na ADR-013 e na ADR-008. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3` | **Não é evidente como decisão própria.** O e-mail já tinha saído da cadeia de canais em `16d93d2` (ADR-014); o commit só apaga código morto. |
| Evento `AgendamentoStatusAlterado` com listeners de log e lista de espera | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não é estrutural nem evidente.** Evento síncrono, dentro do processo, para desacoplar dois listeners; reversível sem impacto fora do módulo. Nenhum rastro mostra discussão ou alternativa. |
| Extração da disponibilidade da agenda para um serviço | `e3b2252`, `a09664a`, `8cd4f7d` | **Não é estrutural.** Refatoração local de organização de código (painel e API passam a usar a mesma classe), sem mudança de arquitetura. |
| Hotfix dos lembretes 3h adiantados (fuso por clínica) | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não é uma decisão.** Correção de bug introduzido na unificação; aparece como consequência na ADR-013. |
| "Próximos passos" do documento de 2019: app em React Native com GraphQL e agenda como microsserviço em 2020 | `dd800dc`; `docs/ARQUITETURA.md` | **Não é estável nem evidente.** Intenções escritas pelo CTO que nunca foram decididas nem implementadas: a API saiu REST (ADR-007) e a agenda continua no monólito. Registrado como divergência nas ADR-001 e ADR-007. |
| Regras de deploy: nada de deploy na sexta, congelamento de fim de ano, janela fora do horário comercial | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15); `contexto/slack/geral.md` (2024-12-13); `docs/postmortems/2022-04-12-deploy-travado.md` | **Não é estrutural.** É processo de operação do time, não decisão sobre a estrutura do sistema. |
| Ambiente de desenvolvimento: entrypoint que aguarda o Postgres e roda migrations, remoção do MailHog, imagens com tag fixa | `eff7ee9`, `9ca4b39`, `989d7cc` | **Não é estrutural.** Afeta só o ambiente local de desenvolvimento, não a arquitetura do produto. |
