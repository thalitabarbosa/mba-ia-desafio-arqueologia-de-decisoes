# ADR-013: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Thiago Fonseca, Beatriz Nogueira
- **Relações:** supersedes [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md); depends on [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md)

## Contexto e problema

Em 2022-04-12 o deploy da release 2.14 (coluna `convenio` em `agendamentos`) travou: o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas, um a um, e as clínicas ainda não migradas ficaram com erro 500 no painel, no app e nos lembretes. A primeira ação do postmortem foi "Avaliar o modelo de multi-tenancy". Rafael resumiu os dois problemas a resolver: (1) o tempo de migration cresce com o número de clínicas (380 então, previsão de mais de 600 até o fim de 2023); (2) o deploy passa por um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Fatores de decisão

- Migration com tempo independente do número de clínicas.
- Fim do estado misto durante o deploy.
- Manter o isolamento entre clínicas exigido pela LGPD, com as condições da DPO.
- Compatibilidade com pool de conexões e com os jobs do worker.
- Domínio do time sobre a solução.

## Opções consideradas

1. **(a) Manter um schema por clínica e paralelizar o `tenants:migrate`** (um job por schema). Protótipo da Juliana: de 5h30 para cerca de 50 minutos com 8 processos.
2. **(b) Um banco por clínica.**
3. **(c) Schema único com Row Level Security (RLS) do Postgres.**
4. **(d) Schema único com coluna `tenant_id`, trait `BelongsToTenant` com escopo global, middleware que identifica a clínica do usuário logado (ou do token, na API) e `tenant_id` no payload dos jobs.**

## Decisão

Opção (d). "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto."

- (a) descartada: "só reduz o tempo; não muda a natureza do problema"; o estado misto continua e o paralelismo é limitado pela carga do banco (índices em paralelo podem derrubar o desempenho).
- (b) descartada: piora a migração (380 bancos) e a gestão de conexões, com o limite de conexões do RDS já preocupando.
- (c) descartada: conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão da anterior e ver outra clínica; o mesmo vale para jobs) e "ninguém do time domina RLS". Rafael registrou que pode ser revisitada no futuro.

Riscos aceitos e mitigações combinadas: consultas que fujam do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) podem vazar dados, então foram combinados testes de isolamento entre clínicas e revisão obrigatória desses usos. A perda da separação física exige a criptografia de campos, e a unificação só começaria depois dela em produção ([ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md)).

Implementação: `BelongsToTenant`, `TenantScope` e `TenantContext` (`396964c`); middleware `IdentificarTenant` (`e75b0d0`); migrations movidas para a pasta padrão, com `tenant_id` (`08fab1a`); comando de cópia dos schemas com verificação de contagem (`f60eb60`); testes de isolamento (`f61f605`); remoção do schema por clínica, do `tenants:migrate` e do `tenants:criar` (`827b1b7`). A janela de migração em produção aconteceu num sábado e foi concluída em 2022-06-27 ("contagens batendo em todas as tabelas").

## Consequências

### Positivas

- Deploy com uma única execução de `php artisan migrate`, sem estado misto.
- Menos conexões e menos metadados no banco, efeito colateral citado por Thiago (ver divergência abaixo).

### Negativas

- O isolamento passa a depender da aplicação: qualquer consulta fora do escopo global pode trazer dados de outra clínica. O escopo só filtra quando há tenant no contexto (`TenantScope`), então comandos e jobs sem contexto não são filtrados automaticamente.
- A reescrita do `lembretes:enfileirar` na unificação passou a comparar horários com o `now()` do Postgres (UTC), e os lembretes saíram 3 horas adiantados até o hotfix de 2022-11-08 (`81c9949`), que calcula o "agora" no fuso de cada clínica.
- A primeira versão da API pós-unificação identificava a clínica pelo cabeçalho `X-Clinica` (`827b1b7`); só em `9356b12` passou a usar o dono do token, como a ata previa.

## Divergências entre fontes

**Motivo da unificação.** A ata de 2022-05-20 diz que o motivo é o deploy (tempo de migration e estado misto) e registra explicitamente que a economia de infraestrutura "**não foi motivo da escolha**": "Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy". Em 2023-10-17, no #geral, Helena afirma que "a unificação do banco foi pra economizar no RDS" e Thiago confirma que "a conta caiu bastante depois disso". **Fonte adotada: a ata.** Ela foi escrita no dia da decisão pelas pessoas que decidiram, traz as opções avaliadas e já antecipa e rejeita a leitura de economia. A conversa de 2023 é posterior, informal ("as pessoas falam de memória", `contexto/LEIA-ME.md`), e Thiago confirma a queda de custo, não o motivo. A queda de custo está registrada aqui como consequência, não como motivo.

**`tenant_id` no payload dos jobs.** A ata define que "os jobs carregam o `tenant_id` no payload". O código fez o contrário: `827b1b7` removeu o `tenantId` do construtor de `EnviarLembreteAgendamento`, que no HEAD recebe só o id do agendamento e roda sem tenant no contexto. Esta ADR registra a decisão da ata e a divergência. **Needs Input:** as fontes não dizem se o abandono do `tenant_id` no payload foi uma decisão consciente (por exemplo, porque os ids passaram a ser globais) ou uma omissão.

## Evidências

- Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no `public` com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento), `827b1b7` (remove schema por clínica), `9356b12` (tenant identificado pelo dono do token), `d7a7363` (remove comandos de migração já executados), `81c9949` (lembretes 3h adiantados).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `app/Console/Commands/UnificarSchemas.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-04-12, 2022-06-27); `contexto/slack/geral.md` (2022-11-08, 2023-10-17).
