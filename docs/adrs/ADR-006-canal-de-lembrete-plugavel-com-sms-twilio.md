# ADR-006: Canal de lembrete plugável, com SMS via Twilio como canal

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira, Juliana Prado
- **Relações:** amended by [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Em março de 2020 seis clínicas relataram que "paciente não lê e-mail"; na Odonto Vila Mariana as faltas subiram para 22% em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp. O lembrete só existia por e-mail, e o job chamava o envio de e-mail diretamente.

## Fatores de decisão

- Reduzir faltas, que era o problema de negócio.
- Entregar rápido (WhatsApp oficial era "bem burocrático"; SMS "dá pra fazer rápido").
- Deixar preparado para um canal futuro ("um dia vai ter WhatsApp, deixa preparado").
- Não construir infraestrutura própria de envio ("provedor externo, não vou inventar nada").

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (por exemplo, enviar 24h e 2h antes), proposta de Marcos.
2. **SMS por um provedor externo, atrás de uma interface de canal.**
3. **WhatsApp**, pedido pelas clínicas.

## Decisão

Opção 2. O job deixa de chamar o provedor diretamente: Rafael cria a interface `CanalLembrete` (`enviar($paciente, $mensagem)`), o e-mail vira uma implementação dela e o SMS via **Twilio** outra. O canal é único para todas as clínicas e configurado por variável de ambiente ("por enquanto simples").

- A opção 1 foi descartada porque "o paciente não abre o e-mail, não é questão de horário" (Helena; Rafael concordou).
- A opção 3 ficou para depois por ser burocrática na época; a interface foi pensada para recebê-la ("quando vier whatsapp é só mais uma"), o que aconteceu em 2023 ([ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)).
- Twilio foi escolhido por ter "API simples e tem número brasileiro". **Needs Input:** as fontes não mostram se outros provedores de SMS foram comparados, nem qual foi a análise de custo (Marcos menciona "uns centavos" e uma planilha que não está no material exportado).

## Consequências

### Positivas

- SMS em produção nas parceiras em 2020-03-16 e para o resto na semana seguinte.
- A abstração permitiu um canal `log` para desenvolvimento (`8e6ba6a`) e, em 2023, o WhatsApp com fallback sem grandes mudanças no job ("quase não mexemos no job", Marcos) ("a interface de 2020 se pagou").

### Negativas

- Custo por mensagem e dependência de um provedor externo; em 2024-03 a instabilidade da Twilio gerou jobs presos e SMS repetidos ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Telefones mal formatados viram problema do sistema (correção de telefone sem DDD em `13eb367`).

## Evidências

- Commits: `850b301` (interface de canal pros lembretes), `8aad430` (canal de SMS via Twilio), `ecca671` (configuração dos lembretes no ambiente), `8e6ba6a` (canal log em dev), `4c4d6a8` (testes dos canais).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/EmailCanal.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16).
