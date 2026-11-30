# ADR-004: Lembretes enviados de forma síncrona por comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Rafael Lima (CTO), Juliana Prado
- **Relações:** superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía "lembrete do atendimento para o paciente por e-mail". A ata do kickoff definiu que os lembretes seriam um "comando agendado no cron (detalhes com a Juliana)". Faltava decidir como o envio seria executado.

## Opções consideradas

1. **Um comando Artisan (`lembretes:enviar`), agendado a cada 10 minutos, que busca os agendamentos das próximas 24 horas e envia cada e-mail na hora, de forma síncrona, pelo SMTP.**
2. **Needs Input:** as fontes não registram alternativas avaliadas na época (por exemplo, fila assíncrona). A única justificativa registrada para o envio síncrono é o tamanho da operação.

## Decisão

Opção 1. O comando roda dentro do `schedule:run` chamado pelo cron do servidor, envia o e-mail pelo SMTP configurado e grava `lembrete_enviado_em` no agendamento. Rafael registrou: "por enquanto síncrono mesmo, são 3 clínicas".

## Consequências

### Positivas

- Implementação mínima, sem infraestrutura extra além do cron já existente na VPS ([ADR-003](ADR-003-hospedagem-em-vps-unica.md)).

### Negativas

- O tempo do comando cresce com o número de agendamentos e com a lentidão do SMTP. Em 2020-02-10 uma execução levou 14 minutos; como o cron dispara a cada 10, duas execuções pegaram os mesmos agendamentos e pacientes receberam o lembrete duas ou três vezes. Esse problema motivou a substituição por [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md).

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail), `4115d91` (não enviar lembrete de agendamento cancelado), `136dc02` (testes do comando de lembrete), `d79772d` (o comando é substituído por `lembretes:enfileirar`).
- Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`, `docs/ARQUITETURA.md` (seção "Lembretes").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Lembretes: comando agendado no cron"); `contexto/slack/arquitetura.md` (2019-06-03, "por enquanto síncrono mesmo, são 3 clínicas"; 2020-02-11, diagnóstico da duplicação).
