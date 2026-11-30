# ADR-014: WhatsApp (Cloud API da Meta) como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relações:** amends [ADR-006](ADR-006-canal-de-lembrete-plugavel-com-sms-twilio.md)

## Contexto e problema

Desde 2020 as clínicas pediam WhatsApp, que tinha ficado para depois por ser burocrático ([ADR-006](ADR-006-canal-de-lembrete-plugavel-com-sms-twilio.md)). O lembrete por SMS reduzia faltas, mas "é caro por mensagem e paciente lê muito menos que whatsapp". Num piloto com 40 clínicas em julho e agosto de 2023, as faltas caíram de 18% (com SMS) para 11% (com WhatsApp).

## Fatores de decisão

- Taxa de faltas (resultado do piloto).
- Custo por mensagem.
- Não colocar mais um intermediário guardando dado de paciente.
- Consentimento do paciente para receber por WhatsApp.

## Opções consideradas

1. **Ficar só no SMS**, que já funcionava.
2. **WhatsApp por um BSP (Business Solution Provider)**, "o caminho mais comum" segundo Thiago. Foram olhados dois BSPs.
3. **WhatsApp direto pela Cloud API da Meta, com SMS como fallback.**

## Decisão

Opção 3. A partir de 2023-09-12 o WhatsApp é o canal principal em todas as clínicas, e só vai para pacientes com `aceita_whatsapp` marcado. Sem aceite, ou se a mensagem falhar, sai SMS como antes. A implementação é mais um `CanalLembrete` (`WhatsAppCloud`) e um `CanalComFallback` que tenta os canais na ordem configurada (`whatsapp`, depois `sms`), montado por `FabricaDeCanais`.

- A opção 1 foi descartada porque o SMS corresponde aos 18% de faltas do piloto, é caro e é pouco lido (Rafael).
- A opção 2 foi descartada porque os BSPs "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana). A Cloud API direta "ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

Esta decisão **emenda** a ADR-006: mantém a interface de canal e o SMS via Twilio, mas muda o canal principal e introduz a cadeia de fallback. Como consequência, o canal de e-mail saiu da configuração neste commit (`16d93d2`, que troca `canal` por `canais: [whatsapp, sms]`) e o código morto foi removido em `5b4aca3`.

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto.
- Mudança com pouco impacto no job ("quase não mexemos no job"; "a interface de 2020 se pagou").
- Falha em um canal não impede o lembrete: cai para o próximo; se todos falharem, `FalhaNoEnvioDoLembrete` devolve o job para nova tentativa.

### Negativas

- Duas integrações externas (Meta e Twilio) para manter, com templates que dependem de aprovação da Meta.
- Requer o aceite do paciente (`aceita_whatsapp`), que entrou no cadastro do painel; no app, "entra na próxima versão".
- O paciente que tem só e-mail deixa de receber lembrete (o e-mail não é mais canal).

## Evidências

- Commits: `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback), `5b4aca3` (remove canal de e-mail).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10, pedido original de WhatsApp).
