# ADR 0102: Validação de anexos e armazenamento seguro

- **Status:** Proposto
- **Data:** 2026-12-02

## Contexto

O requisito `RF003` permite o envio de até 5 anexos de até 50 MB por denúncia, com ocultação automática para o público em denúncias canceladas (`visivel_publico`) e reexibição em caso de reativação aprovada, mantendo acesso para agentes da Vigilância Sanitária. Já o `RS005` exige validação rigorosa no servidor e proteção contra execução de arquivos maliciosos.

Armazenar uploads diretamente em pasta pública `media/` expõe risco de execução/serviço direto sem checagem de permissão por perfil.

## Decisão

- Persistir os metadados e o conteúdo binário dos anexos no modelo `Anexo` (`BinaryField` / `bytea` no PostgreSQL), com controle explícito de visibilidade pelo campo `visivel_publico` ([Spec 0003](../specs/0003-denuncias-e-anexos.md)).
- Validar quantidade máxima (5 por denúncia) e tamanho máximo (50 MB por arquivo) no formulário e no `DenunciaService`, além de manter interface de validação de tipo MIME/assinatura e adaptador para scanner antivírus.
- Servir anexos apenas por rotas controladas pelo servidor que verificam permissões do perfil.

## Consequências

- Impede execução direta de arquivos via servidor web estático e simplifica backups atômicos junto ao banco PostgreSQL (`RS007`).
- O armazenamento em `bytea` aumenta o tamanho do banco de dados caso haja muitos anexos próximos ao limite de 50 MB; em escala maior de produção, a camada de service permite migrar o armazenamento binário para Object Storage (ex.: S3) com ACL privada.
- A varredura real de malware depende de integração futura com serviço antivírus dedicado (ex.: ClamAV), isolado por adaptador.
