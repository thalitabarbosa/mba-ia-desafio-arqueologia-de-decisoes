# ADR-009: Migração da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o registro é de Rafael Lima; não se sabe quem mais participou)
- **Relações:** supersedes [ADR-003](ADR-003-hospedagem-em-vps-unica.md)

## Contexto e problema

Desde 2019 a produção rodava numa VPS única ([ADR-003](ADR-003-hospedagem-em-vps-unica.md)). Em 2021-06-07 Rafael registrou no #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". O material exportado registra a decisão só **depois de tomada e executada**. O `contexto/LEIA-ME.md` avisa que isso acontece ("há decisões que aparecem só depois de tomadas").

**Needs Input:** o motivo da migração não aparece em nenhuma fonte. Os rastros anteriores mostram sinais de limite da VPS (Postgres apertado à tarde em 2020-02-12, disco em 85% em 2020-05-06, SMTP lento), mas nenhuma fonte liga esses sinais à decisão de migrar. Também falta a data em que a decisão foi tomada: a data desta ADR é a do primeiro registro explícito.

## Opções consideradas

**Needs Input:** as fontes não registram alternativas (outra VPS maior, outro provedor de nuvem, PaaS). O único indício é de 2020-02-12, quando Rafael recusou abrir conta na AWS "só pra ter fila" e disse que "se um dia a gente for pra lá a gente revê".

## Decisão

Produção passa para a AWS com:

- PostgreSQL gerenciado (RDS), uma instância;
- Redis gerenciado (ElastiCache) para a fila (e, a partir de agosto, sessões e cache, ver [ADR-011](ADR-011-sessoes-e-cache-no-redis.md));
- aplicação e worker em instâncias na AWS, preparadas para ficar atrás de um balanceador de carga (`69b2887`, configuração de proxies confiáveis);
- o agendador do Laravel em contêiner próprio em vez do cron da VPS (`d93c79b`);
- rota de health check para o balanceador (`3f8c39d`);
- o script de deploy da VPS é removido (`cad4e26`); o postmortem de 2022 descreve o deploy feito por uma pipeline.

## Consequências

### Positivas

- Possibilidade de várias instâncias da aplicação atrás de um balanceador (a segunda instância entra em 2021-08).
- Banco e Redis gerenciados, com criptografia de disco no banco (mencionada pela DPO em 2022-05-03).
- Abriu caminho para o armazenamento de anexos no S3 ([ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)).

### Negativas

- Ao colocar duas instâncias, o estado guardado em disco local (anexos e sessões) quebrou: anexos "sumiam" e usuários eram deslogados (2021-08-10). Foi preciso tirar a segunda instância até resolver com [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e [ADR-011](ADR-011-sessoes-e-cache-no-redis.md).
- O limite de conexões do RDS passou a ser uma preocupação (ata de 2022-05-20).
- **Needs Input:** impacto de custo da migração não registrado.

## Evidências

- Commits: `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio), `3f8c39d` (rota de health check).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `routes/web.php`, `scripts/deploy.sh` (removido), `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").
- Rastros: `contexto/slack/arquitetura.md` (2021-06-07; e, como contexto, 2020-02-12 e 2020-05-06); `contexto/LEIA-ME.md`.
