# ADR-010: Anexos no Amazon S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md); relates to [ADR-011](ADR-011-sessoes-e-cache-no-redis.md)

## Contexto e problema

Em 2021-08-09 entrou uma segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento relatou que "o anexo sumiu": exames enviados pela recepção davam 404. Os anexos eram gravados no disco local do servidor (em `storage/app`, disco `anexos`), então o upload caía numa instância e o download na outra. A segunda instância foi retirada até resolver.

## Fatores de decisão

- Arquivos acessíveis por qualquer instância da aplicação.
- Exames e documentos de pacientes não podem ficar públicos.

## Opções consideradas

1. **Amazon S3, com download por URL pré-assinada (`temporaryUrl`) que expira em poucos minutos**, bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put/get.
2. **Needs Input:** as fontes não registram outras alternativas avaliadas (por exemplo, disco compartilhado entre instâncias ou manter o download passando pelo Laravel com o arquivo no S3).

## Decisão

Opção 1, decidida por Rafael: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". Thiago criou o bucket e a role; Juliana implementou upload e download; um comando copiou os ~41 mil arquivos existentes e atualizou o caminho no banco. Em desenvolvimento, o S3 é simulado por um serviço local no compose.

No HEAD, `ArmazenamentoAnexos` grava cada arquivo num caminho por clínica e por agendamento (tenants, id da clínica, agendamentos, id do agendamento, uuid) e gera URLs válidas por 10 minutos.

## Consequências

### Positivas

- Duas instâncias voltaram ao balanceador em 2021-08-18, com upload e download testados alternando instâncias.
- O arquivo nunca é exposto publicamente; o acesso exige passar pela rota autenticada que gera a URL temporária.

### Negativas

- A URL pré-assinada funciona para quem a tiver enquanto não expira; o controle de acesso ao arquivo passa a ser o tempo de validade.
- Dependência de serviço externo e necessidade de simulação local (`72295a3`, `23ac85a`).
- Ajustes posteriores de metadados (`6ac7756`, content-type dos anexos).

## Evidências

- Commits: `72295a3` (disco S3 e serviço S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais para o S3), `6ac7756` (content-type), `e1f518b` (testes com storage fake), `d7a7363` (remove o comando de migração já executado).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
