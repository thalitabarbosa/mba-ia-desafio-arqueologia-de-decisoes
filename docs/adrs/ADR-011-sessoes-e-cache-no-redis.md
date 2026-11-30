# ADR-011: Sessões (e cache) da aplicação no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md); relates to [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

No mesmo incidente de 2021-08-10 que motivou a [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md), usuários do painel eram "deslogados do nada". A sessão era a padrão do Laravel, em arquivo (`storage/framework/sessions`): quando o balanceador mandava a requisição para outra instância, a sessão não existia lá.

## Opções consideradas

1. **Sessão no Redis, usando a conexão que já existia (ElastiCache, introduzido para a fila na [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).**
2. **Needs Input:** as fontes não registram alternativas avaliadas (sessão no banco, sticky sessions no balanceador etc.).

## Decisão

Opção 1: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael). O commit que implementa a mudança também passou o driver de cache para Redis.

**Needs Input:** a troca do cache para Redis aparece só no commit `4e96d46`. As fontes não dizem se foi uma decisão discutida ou só um ajuste junto com a sessão.

## Consequências

### Positivas

- As instâncias da aplicação ficam sem estado de sessão local e podem ser balanceadas livremente.
- O lock de deduplicação de lembretes (`Cache::add`) passa a ser compartilhado entre instâncias e worker.
- Nenhum serviço novo, porque o Redis já existia.

### Negativas

- O Redis passa a concentrar fila, sessões e cache: uma indisponibilidade dele derruba login, deduplicação e envio de lembretes ao mesmo tempo (registrado como risco no [HLD](../HLD.md)).

## Evidências

- Commits: `4e96d46` (sessões no Redis; driver de cache também alterado), `8142e75` (lock no cache contra lembrete duplicado).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`, `docs/ARQUITETURA.md` (seção "Autenticação", que descreve a sessão em arquivo de 2019).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-18).
