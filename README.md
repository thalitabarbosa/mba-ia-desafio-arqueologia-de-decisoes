# Arqueologia de Decisões: Horalis

Entrega do desafio "Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA" (módulo Design Docs com IA). O enunciado original está no repositório base: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) (commit `683762f`).

O objetivo foi reconstruir, a partir do código, do histórico do git e de rastros incompletos, as decisões arquiteturais da Horalis (2019 a 2025) e o retrato da arquitetura atual, **sem inventar nada**: o que as fontes não respondem está marcado como **Needs Input**.

## Como navegar a entrega

Ordem sugerida de leitura:

1. **[docs/adrs/README.md](docs/adrs/README.md)**: índice das 14 ADRs, com linha do tempo, grafo de relações (Mermaid), onde estão os Needs Input e as divergências, e os 12 candidatos que avaliei e descartei pela regra dos 3 Es.
2. **[docs/adrs/](docs/adrs/)**: as ADRs `ADR-001` a `ADR-014` no formato MADR. Para entender a história em poucos minutos, leia os pares de substituição: [ADR-002](docs/adrs/ADR-002-isolamento-por-schema-por-clinica.md) → [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) (tenancy), [ADR-004](docs/adrs/ADR-004-lembretes-sincronos-por-comando-agendado.md) → [ADR-005](docs/adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) (lembretes) e [ADR-003](docs/adrs/ADR-003-hospedagem-em-vps-unica.md) → [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-a-aws.md) (infraestrutura).
3. **[docs/HLD.md](docs/HLD.md)**: o sistema como está no HEAD (objetivo, arquitetura, componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e riscos), com link para a ADR vigente de cada escolha.
4. **[docs/c4/](docs/c4/)**: `docs/c4/horalis-c1.puml` (contexto), `docs/c4/horalis-c2.puml` (containers) e `docs/c4/horalis-c3.puml` (componentes da aplicação Laravel), com a biblioteca C4 do PlantUML.

Para conferir a compilação:

```
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|---|---|
| **Claude Code** (desktop, modelo Claude Opus) | Agente principal. Criou o fork e o clone completo, leu o `git log`, os diffs e os rastros pelo terminal, cruzou commits com mensagens do Slack, redigiu ADRs, índice, HLD e C4, e rodou as verificações (hashes, caminhos, `-checkonly`, restrições de diff). |
| **PlantUML 1.2026.10** (jar oficial, não é IA) | Validação dos três diagramas com o mesmo `-checkonly` do avaliador e renderização em PNG para conferir visualmente. |
| **Scripts de shell escritos durante o trabalho** | Verificação automática de que todo hash citado existe (`git cat-file -e`) e de que todo caminho citado aparece no histórico da `main` (`git log main -- <caminho>`). |

Não usei os plugins do professor (`claude-mkt-place`). O gerador de ADRs produz status traduzidos, outro formato de data e não cita commits, e o gerador de C4 parte de um FDD que o repositório não tem. Preferi um template MADR próprio, que exige evidências, e dei ao C4 o HLD como entrada no lugar do FDD.

## Como organizei o trabalho

1. **Fontes primeiro, sem conclusões.** Comecei pelo `contexto/LEIA-ME.md`, que avisa que o material é incompleto e que "as pessoas falam de memória". Depois li as duas atas, o e-mail da DPO, os dois canais do Slack, o postmortem e o `docs/ARQUITETURA.md`, incluindo o histórico deste último (`fd9a487`, `dd800dc`).
2. **Histórico do git.** Listei os 163 commits em ordem cronológica e, para os que pareciam estruturais, olhei `git show --stat` e o diff. Também procurei corpos de mensagem: só os três reverts do Meilisearch têm corpo, então o "porquê" nunca está nos commits.
3. **Código do HEAD.** Li rotas, kernels, middleware de tenancy, models, comandos, job, canais de lembrete, anexos, criptografia, migrations, `docker-compose.yml`, Dockerfile e entrypoint, para saber o que está vigente.
4. **Mapa de candidatos.** Montei uma lista de cerca de 25 mudanças candidatas e, para cada uma, anotei: commit(s), rastro com o porquê (se houver), alternativas citadas, se foi desfeita depois e o resultado dos 3 Es. Daí saíram as 14 ADRs e os 12 descartes.
5. **ADRs em ordem cronológica.** A data de cada ADR é a de um commit ou rastro citado nela, dentro da janela entre o primeiro registro da decisão e o último commit que a implementa. Escrevi as relações nos dois lados de cada substituição e emenda.
6. **Verificação mecânica** de hashes e caminhos. Corrigi tudo que o script apontou (ver erros abaixo).
7. **Índice**, depois **HLD** (conferido no HEAD), depois **C4** a partir do HLD, compilado logo após escrever o primeiro nível.
8. **Checagem final das restrições**: `git merge-base --is-ancestor 683762f main` e `git diff --stat` fora das pastas permitidas.

## Prompts que escrevi ou adaptei

Prompt de mapeamento, usado antes de escrever qualquer ADR:

```
Você é um arqueólogo de decisões. Fontes: o git log completo (com --stat dos commits
estruturais), o código do HEAD e os rastros em contexto/, docs/ARQUITETURA.md e
docs/postmortems/. Para cada mudança que possa ser uma decisão arquitetural, monte uma
linha com: (1) commit(s) que a implementam, com hash e data; (2) rastro que diz POR QUÊ,
com arquivo e data da mensagem, citando o trecho; (3) alternativas citadas nas fontes;
(4) se foi desfeita ou substituída depois e por qual commit; (5) avaliação pelos 3 Es
(estrutural, evidente, estável). Regras: não deduza motivo que não esteja escrito numa
fonte. Se o porquê ou as alternativas não aparecem, escreva "Needs Input: <o que falta
saber>". Se duas fontes discordam sobre o motivo, liste as duas com data e autor.
```

Prompt para redigir cada ADR, adaptado do gerador de ADRs do curso:

```
Escreva a ADR-NNN em MADR, em português, sobre UMA única decisão: <decisão>.
Metadados em lista no topo: Status (use exatamente Proposed, Accepted, Rejected,
Deprecated ou Superseded, sem traduzir), Data no formato AAAA-MM-DD igual à data de um
commit ou rastro que você vai citar, Decisores, Relações (supersedes, superseded by,
amends, amended by, depends on, relates to), sempre com link para o arquivo.
Seções: Contexto e problema, Fatores de decisão, Opções consideradas, Decisão,
Consequências (Positivas e Negativas), Divergências entre fontes (se houver) e
Evidências (commits por hash curto, arquivos com caminho real do repositório, rastros).
Toda citação entre aspas precisa ser literal da fonte. Não escreva sua opinião nem
riscos novos; riscos vão para o HLD. Onde a fonte não responde, escreva "Needs Input:"
e diga o que falta saber.
```

Prompt de auditoria, rodado sobre cada ADR pronta:

```
Para cada afirmação de motivo, alternativa ou consequência nesta ADR, diga de qual fonte
ela saiu (arquivo + data, ou hash). Marque como SEM FONTE qualquer afirmação que você
tenha inferido. Confira também se cada trecho entre aspas existe literalmente na fonte.
```

## Erros da IA que peguei

1. **Citações "arrumadas" que não eram literais.** Na primeira versão da ADR-008 a IA escreveu que as alternativas de JWT "reinventam sessão em cima de jwt", e nas ADR-006 e ADR-014 pôs entre aspas "quase sem mexer no job". **Evidência:** no `contexto/slack/arquitetura.md` (2021-02-17) a frase do Rafael é "aí a gente reinventa sessão em cima de jwt", e no `contexto/slack/geral.md` (2023-09-12) o Marcos escreveu "quase não mexemos no job". **Correção:** troquei pelas frases literais, com o autor, e conferi contra as fontes todas as outras citações entre aspas das ADRs.
2. **Caminhos que não existem tratados como evidência.** A IA citou, formatados como caminho, LEIA-ME.md (sem a pasta), o padrão de chave do S3 dos anexos e as rotas `/api/v1` e `/api/v2`. **Evidência:** o script de verificação (`git log main -- <caminho>` vazio) apontou os seis casos; pelo critério do desafio, qualquer um deles reprovaria a ADR. **Correção:** usei o caminho completo `contexto/LEIA-ME.md` e tirei da formatação de código o que não é arquivo do repositório.
3. **Uma linha de metadados que contradizia o grafo.** Para mostrar quem dependia delas, a IA escreveu nas ADR-001 e ADR-012 "(que *depends on* esta)". Um leitor ou script veria uma relação no sentido inverso. **Evidência:** cruzando o grafo Mermaid com as linhas "Relações", essas duas ADRs pareciam declarar dependências que não existem. **Correção:** reescrevi como "nenhuma declarada por esta ADR", sem os termos de relação.
4. **Relação sem tecnologia no C2.** A relação Paciente → App saiu só com "Usa", e o requisito pede tecnologia ou protocolo em toda relação do C2. Percebi ao revisar o PNG renderizado e completei.

Além disso, o `docs/ARQUITETURA.md` (2019) descreve como vigente o que já mudou: schema por clínica, VPS, lembrete por e-mail, sessão em arquivo e disco local. A IA tende a repetir esse conteúdo. Por isso o HLD foi conferido arquivo a arquivo contra o HEAD, e o documento antigo aparece como risco R11 no HLD, sem ser corrigido.

## Restrições respeitadas

- Mudei só `README.md`, `docs/adrs/`, `docs/HLD.md` e `docs/c4/`. Código, configuração, testes e rastros ficaram como estão. Problemas encontrados no código (por exemplo, o job sem `tenant_id` e tokens sem expiração) estão na seção de riscos do HLD.
- O histórico do base está intacto: meus commits entram por cima de `683762f`, sem rebase nem force push.
