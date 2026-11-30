# ADR-005: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado
- **Relações:** supersedes [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md); relates to [ADR-003](ADR-003-hospedagem-em-vps-unica.md)

## Contexto e problema

Em fevereiro de 2020 a Clínica Movimento reclamou que pacientes recebiam o mesmo lembrete duas ou três vezes. O `lembretes:enviar` ([ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md)) levou 14 minutos numa execução: o envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde. Como o cron dispara a cada 10 minutos, execuções se sobrepunham e pegavam os mesmos agendamentos. Usar só `withoutOverlapping` resolveria a duplicação, mas atrasaria os lembretes ("resolve a duplicação, não o tempo").

## Fatores de decisão

- Tirar o envio de dentro do comando agendado.
- Não aumentar a carga do Postgres, que já ficava apertado na VPS à tarde.
- Não depender de um provedor de nuvem em que a empresa não estava.

## Opções consideradas

1. **Fila com driver `database`** (tabela `jobs` no Postgres). O mais fácil, sem serviço novo.
2. **Fila no Redis com um worker em contêiner separado.**
3. **Amazon SQS.**

## Decisão

Opção 2. O comando passa a se chamar `lembretes:enfileirar` e só seleciona o que precisa sair, despachando um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes` (separada da `default` "pq vai ter outras coisas lá"). O agendamento do comando ganha `withoutOverlapping` e um lock no cache por agendamento impede despachar o mesmo lembrete duas vezes.

- O driver `database` foi descartado porque o worker faz polling e lock na tabela `jobs` o tempo todo, o que pesaria no Postgres, e porque não se sabia em qual schema a tabela ficaria (consequência da [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md)).
- SQS foi descartado porque a empresa não estava na AWS ("não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê").

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos e as reclamações de duplicidade pararam (2020-02-17 e 2020-02-18).
- O job isolado permitiu trocar o canal de envio sem mexer no agendamento ([ADR-006](ADR-006-canal-de-lembrete-plugavel-com-sms-twilio.md)).
- Durante o incidente de 2022-04-12 os jobs ficaram no Redis e puderam ser reprocessados com `queue:retry` (postmortem).
- O Redis introduzido aqui foi reaproveitado depois para sessões e cache ([ADR-011](ADR-011-sessoes-e-cache-no-redis.md)).

### Negativas

- Mais um serviço (Redis) e mais um processo (worker) para operar, além da tabela de jobs falhos (`6252025`).
- A configuração de timeout e tentativas entre job e worker precisa ser coerente. Em 2024-03 um timeout do job maior que o do worker fez jobs serem mortos e reprocessados, com SMS repetidos, até o ajuste em `83763e2`.

## Evidências

- Commits: `e4cf1d5` (Redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`, com `withoutOverlapping`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila), `83763e2` (ajuste de timeout, tries e backoff).
- Arquivos: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18, diagnóstico, opções e decisão; 2024-03-12, ajuste de timeouts).
