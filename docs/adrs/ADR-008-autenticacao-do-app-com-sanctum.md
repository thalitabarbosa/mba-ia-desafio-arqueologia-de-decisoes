# ADR-008: Autenticação do app do paciente com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
- **Relações:** depends on [ADR-007](ADR-007-api-rest-versionada-na-url.md)

## Contexto e problema

A API do app ([ADR-007](ADR-007-api-rest-versionada-na-url.md)) precisava autenticar pacientes, que até então não acessavam o sistema. Um requisito operacional apareceu na discussão: quando o paciente perde o celular ou a clínica bloqueia o paciente, é preciso derrubar o acesso.

## Fatores de decisão

- Revogação simples de acesso.
- Preferência por solução oficial do framework, com menos dependências de terceiros.

## Opções consideradas

1. **JWT com tymon/jwt-auth**, proposto por Beatriz, que o usava no emprego anterior.
2. **JWT com blacklist no cache ou token curto com refresh**, como forma de revogar.
3. **Laravel Sanctum: token opaco guardado no banco, um token por dispositivo.**

## Decisão

Opção 3. "Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha" (Rafael). JWT stateless foi descartado por ser "chato de revogar"; com as alternativas de revogação, nas palavras de Rafael, "a gente reinventa sessão em cima de jwt". Beatriz concordou: "é oficial do laravel, menos uma dependência de terceiro". Fechado: "REST, /api/v1, Sanctum com um token por dispositivo".

Na época do schema por clínica ([ADR-002](ADR-002-isolamento-por-schema-por-clinica.md)), a tabela `personal_access_tokens` ficou no schema de cada clínica, e o app enviava o slug da clínica no login e no cabeçalho `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum. Com a unificação ([ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)) o tenant passou a ser identificado pelo dono do token (`9356b12`); o login continua recebendo o slug da clínica.

## Consequências

### Positivas

- Revogação por exclusão do registro do token; um token por dispositivo (o nome do dispositivo é aceito no login).
- Sem dependência de biblioteca de terceiros para autenticação.

### Negativas

- Cada requisição autenticada consulta o banco para validar o token.
- No HEAD, `config/sanctum.php` mantém `expiration` nulo: os tokens não expiram sozinhos e dependem de revogação explícita (registrado como risco no [HLD](../HLD.md)).

## Evidências

- Commits: `4381c6b` (instala Sanctum), `e75f608` (login do paciente por token), `7e10085` (senha do app na ficha do paciente), `9356b12` (tenant identificado pelo dono do token), `40d1dc9` (migration de `expires_at` no upgrade para Laravel 10).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Http/Middleware/IdentificarTenantPorCabecalho.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
