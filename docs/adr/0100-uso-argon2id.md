# ADR 0100: Uso de Argon2id para hashing de senhas

- **Status:** Proposto
- **Data:** 2026-12-02

## Contexto

O requisito de segurança `RS001` ([PRD 0001](../prd/0001-safefood.md)) determina que as senhas dos usuários nunca sejam armazenadas em texto simples e exige explicitamente o uso de **Argon2id** com salt individual.

Por padrão, o Django utiliza `PBKDF2PasswordHasher`, que não atende à especificação de segurança definida para o SafeFood.

## Decisão

Configurar `PASSWORD_HASHERS` em `safefood/settings.py` priorizando `django.contrib.auth.hashers.Argon2PasswordHasher` (via biblioteca `argon2-cffi`, utilizando a variante Argon2id por padrão).

## Consequências

- O sistema passa a cumprir integralmente o requisito `RS001` com resistência superior a ataques de força bruta por GPU/ASIC ([Spec 0002](../specs/0002-cadastro-e-autenticacao.md)).
- Passa a existir dependência explícita da biblioteca `argon2-cffi` no `requirements.txt`.
- O custo de CPU e memória por operação de hash/verificação de login é maior do que com PBKDF2, exigindo atenção ao dimensionamento em ambiente de produção.
