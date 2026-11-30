# HLD: Horalis (estado atual)

> Retrato do sistema no HEAD da `main` (último commit de código: `989d7cc`, 2025-11-18), conferido no código. Onde a produção não é descrita pelo repositório (infraestrutura na AWS), a fonte é citada. Cada escolha com ADR vigente aponta para ela; o histórico completo das decisões está em [docs/adrs](adrs/README.md) e os diagramas em [docs/c4](c4/).

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, o sistema precisa:

- oferecer à **recepção e aos profissionais** um painel web para agenda, pacientes, agendamentos, anexos e lista de espera;
- oferecer ao **app do paciente** (cliente mobile fora deste repositório) uma API estável para ver horários livres, marcar, reagendar, listar e cancelar agendamentos;
- enviar **lembretes automáticos** de consulta com até 24 horas de antecedência, por WhatsApp e, como alternativa, por SMS;
- manter **isolados os dados de cada clínica** e proteger dados sensíveis de saúde (LGPD), com centenas de clínicas no mesmo banco (900 clínicas ativas em 2025-02, segundo o #geral).

## 2. Arquitetura geral

Monólito **PHP 8.2 / Laravel 10** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) com três portas de entrada sobre o mesmo código e o mesmo banco:

1. **Painel web** em Blade, renderizado no servidor (rotas em `routes/web.php`).
2. **API REST** versionada na URL, `/api/v1` (`routes/api.php`, [ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)), autenticada com Sanctum ([ADR-008](adrs/ADR-008-autenticacao-do-app-com-sanctum.md)).
3. **Processos em segundo plano**: o *scheduler* roda `lembretes:enfileirar` a cada 10 minutos e o *worker* consome a fila `notificacoes` no Redis ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).

Multi-tenancy em **schema único com `tenant_id`** e escopo global na aplicação ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)). CPF e notas clínicas são criptografados campo a campo ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md)).

```mermaid
flowchart LR
    R[Recepção / profissionais<br/>navegador] -->|HTTPS| N[nginx]
    P[App do paciente] -->|HTTPS JSON /api/v1| N
    N -->|FastCGI| A[app<br/>PHP-FPM Laravel]
    S[scheduler<br/>schedule:work] -->|enfileira jobs| RD[(Redis<br/>fila, sessão, cache)]
    A -->|SQL| PG[(PostgreSQL)]
    A --> RD
    A -->|S3 API| S3[(S3<br/>anexos)]
    S -->|SQL| PG
    W[worker<br/>queue:work] -->|consome notificacoes| RD
    W -->|SQL| PG
    W -->|HTTPS| WA[WhatsApp Cloud API]
    W -->|HTTPS| TW[Twilio SMS]
    A -.->|erros| SE[Sentry]
    W -.->|erros| SE
```

### Implantação

- **Desenvolvimento** (`docker-compose.yml`): `nginx` (1.27), `app` (PHP-FPM, roda migrations e seed na subida), `worker`, `scheduler`, `postgres` (16), `redis` (7.2) e `s3` (adobe/s3mock com o bucket `horalis-anexos`). Os canais de lembrete usam o driver `log`.
- **Produção** (não descrita no repositório; fontes: `contexto/slack/arquitetura.md` 2021-06-07 e 2021-08-18, e `docs/postmortems/2022-04-12-deploy-travado.md`): AWS ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)) com RDS PostgreSQL (uma instância), ElastiCache Redis, bucket S3 privado ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)), duas ou mais instâncias da aplicação atrás de um balanceador de carga (`app/Http/Middleware/TrustProxies.php`), contêiner de worker e contêiner de scheduler. O deploy é feito por uma pipeline que atualiza o código, roda `php artisan migrate` e reinicia o worker. A configuração da pipeline não está no repositório.

## 3. Componentes

| Componente | Onde está | Responsabilidade |
|---|---|---|
| Controllers do painel | `app/Http/Controllers` (`AgendaController`, `AgendamentoController`, `PacienteController`, `ProfissionalController`, `AnexoController`, `ListaEsperaController`, `Authogincontroller`) | Telas Blade de agenda, agendamentos, pacientes, profissionais, anexos, lista de espera e login. |
| Controllers da API v1 | `app/Http/Controllers/Api/V1` (`AuthController`, `HorarioController`, `AgendamentoController`) + `app/Http/Resources/AgendamentoResource.php` | Emissão de token do paciente, horários livres, criação/reagendamento, listagem e cancelamento. |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php` | Identifica a clínica pelo usuário autenticado (equipe ou paciente dono do token), guarda no contexto da requisição, filtra consultas Eloquent e preenche `tenant_id` na criação ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)). |
| Disponibilidade da agenda | `app/Agenda/Disponibilidade.php` | Calcula horários livres a partir das faixas do profissional, bloqueios, feriados (`config/feriados.php`) e agendamentos não cancelados; detecta conflito. Usada pelo painel e pela API. |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/*` | O comando seleciona, por clínica e no fuso dela, os agendamentos ativos das próximas 24h sem lembrete e despacha um job por agendamento (com lock no cache contra duplicidade). O job monta a mensagem e envia pelo `CanalComFallback`: WhatsApp Cloud API para quem aceitou, depois SMS Twilio ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-006](adrs/ADR-006-canal-de-lembrete-plugavel-com-sms-twilio.md), [ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)). |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava arquivos no disco `s3` por clínica e agendamento e gera URL pré-assinada de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)). |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` em `Paciente` e `Agendamento`, comando `pacientes:criptografar` | Criptografia de CPF e notas clínicas e HMAC-SHA256 do CPF para busca ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md)). |
| Eventos de domínio | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php` | Na mudança de status, registra a transição no log e, no cancelamento, marca como avisadas as entradas da lista de espera da mesma data/profissional. Os listeners rodam de forma síncrona. |
| Relatórios | `app/Console/Commands/RelatorioFaltas.php` | `relatorios:faltas {clinica} --mes=` com taxa de faltas por profissional. |
| Health check | `routes/web.php` (`GET /health`) | Resposta `{"status":"ok"}` para o balanceador. |

## 4. Fluxo de requisição

### 4.1 Painel (navegador)

1. O navegador chama o nginx, que serve `public/` e repassa PHP ao `app:9000` via FastCGI (`docker/nginx/default.conf`).
2. Grupo `web`: cookies criptografados, sessão no Redis ([ADR-011](adrs/ADR-011-sessoes-e-cache-no-redis.md)), CSRF.
3. `auth` verifica o login da equipe (`users`) e `tenant` (`IdentificarTenant`) carrega a clínica do usuário em `TenantContext`.
4. O controller usa models com `BelongsToTenant`; o `TenantScope` adiciona `where tenant_id = ?` a toda consulta Eloquent.
5. A view Blade é renderizada no servidor. Ao mudar o status de um agendamento, `Agendamento::alterarStatus` dispara `AgendamentoStatusAlterado`.

### 4.2 App do paciente (API)

1. `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo`: o `AuthController` define o tenant pelo slug, confere a senha e cria um token Sanctum para o `Paciente`.
2. Demais rotas: `Authorization: Bearer <token>` → `auth:sanctum` resolve o paciente dono do token → `tenant` define a clínica pelo `tenant_id` do paciente.
3. `POST /api/v1/agendamentos` abre transação, trava o profissional (`lockForUpdate`), checa conflito (409) e se o horário está na agenda (422), cria o agendamento e, se vier `reagendar_de`, cancela o anterior.

### 4.3 Lembrete (assíncrono)

```mermaid
sequenceDiagram
    participant SC as scheduler
    participant PG as PostgreSQL
    participant RD as Redis
    participant WK as worker
    participant WA as WhatsApp Cloud API
    participant TW as Twilio
    SC->>PG: a cada 10 min: agendamentos ativos nas próximas 24h, por clínica e no fuso dela
    SC->>RD: Cache::add lock por agendamento + dispatch EnviarLembreteAgendamento (fila notificacoes)
    WK->>RD: consome job (tries 3, timeout 30s, backoff 30/120/300s)
    WK->>PG: carrega agendamento, paciente, profissional, clínica
    alt paciente aceita WhatsApp
        WK->>WA: POST template lembrete_consulta
    end
    alt sem aceite ou falha no WhatsApp
        WK->>TW: POST Messages.json
    end
    WK->>PG: grava lembrete_enviado_em
```

## 5. Modelo de dados

PostgreSQL, **schema único** (`public`). Todas as tabelas da clínica têm `tenant_id` com FK para `tenants` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    tenants ||--o{ agendamentos : ""
    tenants ||--o{ lista_espera : ""
    profissionais ||--o{ disponibilidades : "faixas por dia da semana"
    profissionais ||--o{ bloqueios : "ou bloqueio da clínica inteira"
    pacientes ||--o{ agendamentos : ""
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : ""
    agendamentos ||--o{ anexos : ""
    pacientes ||--o{ lista_espera : ""
    pacientes ||--o{ personal_access_tokens : "tokenable"
```

| Tabela | Campos relevantes |
|---|---|
| `tenants` | `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`) |
| `users` | `tenant_id`, `name`, `email` (único global), `password`, `papel` (admin, recepcao, profissional) |
| `profissionais`, `servicos` | `nome`, `ativo`; `duracao_minutos` |
| `disponibilidades` | `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` |
| `bloqueios` | `profissional_id` (nulo = clínica inteira), `data`, `data_fim`, `motivo` |
| `pacientes` | `cpf` (**criptografado**), `cpf_hash` (HMAC, indexado), `telefone`, `email` (único por clínica), `senha` (hash, para o app), `aceita_whatsapp` |
| `agendamentos` | `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (agendado, confirmado, cancelado, faltou, realizado), `notas_clinicas` (**criptografado**), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` |
| `anexos` | `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` |
| `lista_espera` | `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `avisado_em` |
| `personal_access_tokens` | tokens Sanctum dos pacientes (`expires_at` existe, mas a expiração está desligada em `config/sanctum.php`) |
| `failed_jobs`, `password_resets` | infraestrutura do Laravel |

Fila, sessão e cache ficam no Redis, não no banco ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-011](adrs/ADR-011-sessoes-e-cache-no-redis.md)). Arquivos ficam no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)).

## 6. Interfaces públicas

### API do app do paciente (`/api/v1`, JSON)

| Método e rota | Autenticação | Descrição |
|---|---|---|
| `POST /api/v1/auth/token` | nenhuma | `{email, senha, clinica, dispositivo?}` → `201 {token, tipo: "Bearer", paciente}`; `422` em credenciais inválidas |
| `GET /api/v1/horarios?profissional_id=&servico_id=&data=AAAA-MM-DD` | Bearer | horários livres (`H:i`); recusa data no passado |
| `GET /api/v1/agendamentos` | Bearer | agendamentos do paciente, paginados (20) |
| `POST /api/v1/agendamentos` | Bearer | `{profissional_id, servico_id, inicio: "AAAA-MM-DD HH:MM", convenio?, reagendar_de?}` → `201`; `409` se o horário foi ocupado; `422` se fora da agenda |
| `DELETE /api/v1/agendamentos/{id}` | Bearer | cancela; `404` se o agendamento não é do paciente |

Política de versão: mudança incompatível vira `/api/v2` e a `v1` continua no ar ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)). Rate limit do grupo `api` definido em `app/Providers/RouteServiceProvider.php`.

### Painel e operação

- Painel web (sessão + CSRF): `/login`, `/agenda`, `/agendamentos/novo`, `/agendamentos/{id}/status`, `/agendamentos/{id}/anexos`, `/anexos/{id}` (redireciona para a URL pré-assinada), `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `/profissionais`, `/lista-espera`.
- `GET /health` para o balanceador.
- Comandos Artisan: `lembretes:enfileirar` (agendado), `relatorios:faltas`, `pacientes:criptografar`.

### Integrações de saída

- **WhatsApp Cloud API (Meta)**: `POST https://graph.facebook.com/{versão}/{phone_number_id}/messages`, template `lembrete_consulta` ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)).
- **Twilio**: `POST https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json` ([ADR-006](adrs/ADR-006-canal-de-lembrete-plugavel-com-sms-twilio.md)).
- **Amazon S3**: put/get e URLs pré-assinadas.
- **Sentry**: envio de exceções (`sentry/sentry-laravel` 4).

## 7. Escalabilidade

- **Aplicação sem estado local**: sessão e cache no Redis e arquivos no S3 permitem várias instâncias atrás do balanceador ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md), [ADR-011](adrs/ADR-011-sessoes-e-cache-no-redis.md)).
- **Migrations** rodam uma vez, independentemente do número de clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)); índices por `tenant_id` nas tabelas da clínica.
- **Lembretes** escalam pelo número de workers; o comando de enfileiramento só seleciona IDs, e o `withoutOverlapping` impede execuções sobrepostas.
- **Gargalos conhecidos**: uma única instância de PostgreSQL (RDS) para todas as clínicas; o `lembretes:enfileirar` percorre todas as clínicas em sequência a cada 10 minutos; busca de pacientes por nome direto no banco (um buscador dedicado foi testado em 2023 e revertido, ver o [índice](adrs/README.md)).

## 8. Segurança

- **Isolamento entre clínicas** na aplicação: `IdentificarTenant` + `TenantScope` + testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Criptografia de campo** de `cpf` e `notas_clinicas` com a `APP_KEY`; busca por `cpf_hash` com `CPF_HASH_KEY` separada ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md)). Em produção o banco também tem criptografia de disco (e-mail da DPO, 2022-05-03).
- **Autenticação**: equipe com sessão (senha com hash, papéis admin/recepção/profissional); paciente com token opaco Sanctum, um por dispositivo, revogável ([ADR-008](adrs/ADR-008-autenticacao-do-app-com-sanctum.md)).
- **Anexos** em bucket privado, entregues só por URL pré-assinada de 10 minutos depois da rota autenticada; upload limitado a 10 MB e a pdf, jpg, png e txt ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)).
- **Transporte e borda**: `TrustProxies` para rodar atrás do balanceador; nginx bloqueia arquivos ocultos.
- Na API, um agendamento de outro paciente responde `404` (`c982411`).

## 9. Observabilidade

- **Erros**: Sentry (`config/sentry.php`, DSN por ambiente). O postmortem de 2022 registra alertas por volume de erro.
- **Logs**: canal configurável; em `.env.example` é `stderr` (logs dos contêineres). Eventos de negócio logados: mudança de status de agendamento (com usuário), aviso da lista de espera, envio pelo canal `log` e falhas por canal no fallback.
- **Saúde**: `GET /health`; healthchecks do compose para postgres, redis e app.
- **Fila**: jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Lacunas**: não há métricas de aplicação nem tracing (`SENTRY_TRACES_SAMPLE_RATE=0` em `.env.example`), nem medição de taxa de entrega dos lembretes por canal.

## 10. Riscos

| # | Risco | Evidência no código ou nas fontes |
|---|---|---|
| R1 | **Vazamento entre clínicas por consulta fora do escopo global.** O `TenantScope` só filtra quando há tenant no contexto. Comandos e jobs rodam sem contexto, e consultas com `DB::table`, SQL cru ou `withoutGlobalScopes` não são filtradas. A mitigação combinada era revisão obrigatória e testes. | `app/Tenancy/TenantScope.php`; `app/Console/Commands/CriptografarDadosPacientes.php` usa `DB::table`; ata de 2022-05-20 |
| R2 | **Job de lembrete sem `tenant_id` no payload**, ao contrário do combinado na ata: o worker carrega o agendamento só pelo id, sem tenant no contexto. | `app/Jobs/EnviarLembreteAgendamento.php`; [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) |
| R3 | **`tenant_id` nulo permitido** nas tabelas da clínica (FK `nullable` desde a migração). Um registro criado sem contexto fica sem clínica. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` |
| R4 | **Tokens da API não expiram** (`expiration` nulo). Um token vazado vale até ser revogado. | `config/sanctum.php` |
| R5 | **Rotação de chaves de criptografia não prevista**: perder ou trocar `APP_KEY` ou `CPF_HASH_KEY` torna CPF e notas ilegíveis ou a busca por CPF inútil. | `app/Criptografia/HashCpf.php`; casts `encrypted` |
| R6 | **Redis como ponto único** para fila, sessão, cache e locks de lembrete. | `.env.example`; [ADR-011](adrs/ADR-011-sessoes-e-cache-no-redis.md) |
| R7 | **Banco único para todas as clínicas**; crescimento de clínicas e de `agendamentos` concentra carga numa instância. | ata de 2022-05-20 (limite de conexões do RDS) |
| R8 | **Dependência de provedores externos de mensagem** (Meta e Twilio); falha em ambos devolve o job à fila e, esgotadas as tentativas, o lembrete não sai. | `app/Lembretes/CanalComFallback.php`; incidente de 2024-03-12 |
| R9 | **Lista de espera não avisa o paciente de fato**: o listener só marca `avisado_em` e escreve no log. | `app/Listeners/AvisarListaEspera.php` |
| R10 | **Fuso horário**: horários são gravados no fuso da clínica e comparados em PHP; o incidente de 2022-11-08 mostra a fragilidade quando a comparação vai para o banco (UTC). | `app/Models/Tenant.php` (`agora()`); `81c9949` |
| R11 | **Documentação defasada**: `docs/ARQUITETURA.md` (2019) ainda descreve schema por clínica, VPS, e-mail, sessão em arquivo e disco local, o que pode levar pessoas e agentes de IA a tratar como vigente o que já mudou. | `docs/ARQUITETURA.md`; ADRs substituídas |
| R12 | **Infraestrutura de produção fora do repositório** (pipeline, AWS): não versionada aqui e só conhecida pelos rastros. | `contexto/slack/arquitetura.md`; postmortem de 2022 |
