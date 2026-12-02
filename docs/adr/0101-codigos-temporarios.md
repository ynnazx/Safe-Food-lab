# ADR 0101: Códigos temporários de verificação via e-mail

- **Status:** Proposto
- **Data:** 2026-12-02

## Contexto

Os requisitos `RF001`, `RF002` e `RS012` ([PRD 0001](../prd/0001-safefood.md)) exigem múltiplos fluxos baseados em códigos temporários enviados por e-mail: confirmação de cadastro (validade de 5 minutos), login sem senha (validade de 5 minutos) e recuperação de senha (validade de 15 minutos), com máximo de 3 tentativas por código e limite de 5 solicitações por hora.

A proposta SQL inicial previa apenas `codigo_autorizacao` (para cadastro de agentes e administradores), sem persistência para códigos temporários de autenticação e verificação.

## Decisão

- Criar o modelo `CodigoTemporario` em `core/models.py` (tabela `codigo_temporario`) associado a `Usuario`, diferenciando os fluxos pelo campo `tipo` (`confirmacao_email`, `login_codigo`, `recuperacao_senha`).
- Armazenar apenas o hash SHA-256 do código (`codigo_hash`), nunca o código em texto simples.
- Controlar `expirado_em`, `tentativas`, `max_tentativas` (3) e o limite de 5 solicitações por hora por e-mail/usuário em `AuthService` ([Spec 0002](../specs/0002-cadastro-e-autenticacao.md)).

## Consequências

- Os códigos não ficam expostos em claro no banco de dados nem na auditoria, atendendo ao `RS012`.
- Há uma tabela adicional no esquema PostgreSQL em relação à proposta SQL inicial, documentada como ajuste na conciliação do PRD.
- Exige controle de limpeza ou expiração lógica de códigos vencidos para evitar acúmulo na tabela.
