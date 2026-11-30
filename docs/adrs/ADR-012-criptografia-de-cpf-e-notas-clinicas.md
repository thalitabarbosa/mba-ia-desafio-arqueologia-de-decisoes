# ADR-012: Criptografia em nível de campo para CPF e notas clínicas, com hash com chave para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), por orientação de Paula Mendes (DPO, consultoria externa)
- **Relações:** nenhuma declarada por esta ADR (a [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) é que declara dependência desta)

## Contexto e problema

Depois do incidente de 2022-04-12, o time passou a avaliar a unificação dos schemas das clínicas e consultou a DPO. A resposta de 2022-05-03 diz que unificar não é proibido pela LGPD, mas elimina a proteção que a separação física dava "de graça". Com tudo numa base só, uma consulta mal escrita ou qualquer acesso direto ao banco enxergaria dados sensíveis em texto claro. A recepção busca paciente por CPF "o tempo todo", então a busca precisava continuar funcionando.

## Fatores de decisão

- Dado de saúde (notas clínicas) e CPF ilegíveis para quem acessa a tabela diretamente.
- Busca por CPF preservada.
- Chaves fora do banco.
- Ordem: criptografar e converter antes de qualquer unificação.

## Opções consideradas

1. **Contar com a criptografia em repouso do banco gerenciado (disco do RDS).** Já estava ativa.
2. **Criptografia campo a campo pela aplicação para `cpf` e `notas_clinicas`, com uma coluna de hash com chave (HMAC) do CPF para a busca.**

## Decisão

Opção 2. A criptografia em repouso foi considerada insuficiente pela DPO: "protege contra outro tipo de risco (alguém levar o disco ou um backup)", mas não contra acesso pela aplicação nem contra consultas. Rafael respondeu em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu."

Implementação: cast `encrypted` do Laravel em `Paciente::cpf` e `Agendamento::notas_clinicas`; coluna `cpf_hash` com HMAC-SHA256 dos dígitos usando uma chave própria (`CPF_HASH_KEY`); comando `pacientes:criptografar` para converter os dados existentes.

## Consequências

### Positivas

- Quem lê a tabela vê só texto cifrado; a leitura depende da chave da aplicação.
- Busca exata por CPF continua funcionando via `cpf_hash`.
- Condição cumprida para a unificação de [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md).

### Negativas

- Não é possível buscar por parte do CPF nem ordenar por ele; a busca é só por igualdade do hash.
- Perder ou trocar a `APP_KEY` ou a `CPF_HASH_KEY` torna os dados ilegíveis ou a busca inútil; a rotação de chaves não está prevista no código (risco no [HLD](../HLD.md)).
- Consultas com SQL cru (`DB::table`) leem o valor cifrado e precisam decifrar explicitamente.

## Evidências

- Commits: `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes).
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `config/app.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (orientação da DPO e aceite do CTO em 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração": casts e `cpf_hash` em produção desde 17/05).
