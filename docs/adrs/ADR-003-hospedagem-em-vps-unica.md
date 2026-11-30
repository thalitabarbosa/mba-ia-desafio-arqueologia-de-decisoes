# ADR-003: Hospedagem em uma VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** superseded by [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md); relates to [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O MVP precisava de um ambiente de produção para julho de 2019. A ata do kickoff registra, entre os "outros pontos de stack", onde o sistema rodaria e quem cuidaria do servidor.

## Opções consideradas

1. **Uma VPS contratada pelo CTO, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.**
2. **Needs Input:** as fontes não registram nenhuma alternativa avaliada (nuvem gerenciada, PaaS etc.).

## Decisão

Produção em uma única VPS, com o Rafael responsável pelo servidor e pelos backups. O deploy era feito por `scripts/deploy.sh` e o agendador do Laravel era chamado pelo cron do servidor (`scripts/crontab`). Em 2020 o worker da fila passou a rodar na mesma VPS, num contêiner supervisionado (`scripts/supervisor/horalis-worker.conf`).

**Needs Input:** o motivo da escolha não está nas fontes. A ata só diz que a VPS foi "contratada pelo Rafael"; falta saber se pesaram custo, familiaridade do CTO ou outro critério, e se houve alternativa considerada.

## Consequências

### Positivas

- Ambiente simples e barato de operar por uma pessoa durante o MVP.

### Negativas

- Ponto único de falha e capacidade limitada: o Postgres "já fica apertado na VPS de tarde" (2020-02-12) e o disco chegou a 85% com dumps antigos (2020-05-06).
- O SMTP do provedor da VPS era lento à tarde, o que contribuiu para a duplicação de lembretes de 2020 ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Por não estar na AWS, SQS foi descartado como fila em 2020 ("não vou abrir conta na aws só pra ter fila").

## Evidências

- Commits: `48fa4b5` (script de deploy na VPS e crontab), `e4cf1d5` (worker supervisionado e deploy ajustado), `cad4e26` (remoção do script de deploy da VPS, depois da migração da ADR-009).
- Arquivos: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`, `docs/ARQUITETURA.md` (seção "Infraestrutura").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Hospedagem: uma VPS contratada pelo Rafael"); `contexto/slack/arquitetura.md` (2020-02-12 e 2020-05-06).
