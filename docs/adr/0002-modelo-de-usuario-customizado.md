# ADR 0002: Modelo de usuário customizado (`core.Usuario`)

- **Status:** Proposto
- **Data:** 2026-12-02

## Contexto

O SafeFood exige perfis específicos (`usuario_comum`, `agente`, `administrador`), identificação única por `email` e `cpf`, controle de `status_conta` (`pendente`, `ativo`, `inativo`) e confirmação obrigatória de e-mail ([PRD 0001](../prd/0001-safefood.md), `RF001`, `RF002`, `RF010`).

O modelo padrão `django.contrib.auth.models.User` usa `username` como identificador principal e não possui os campos e restrições exigidos pelo domínio. Alterar o modelo de usuário após as primeiras migrations aplicadas gera alto custo de migração.

## Decisão

- Definir o modelo customizado `Usuario` em `core/models.py` herdando de `AbstractBaseUser` e `PermissionsMixin`, com chave primária `UUID` e tabela `usuario`.
- Configurar `AUTH_USER_MODEL = "core.Usuario"` em `safefood/settings.py` antes da criação e aplicação das migrations.
- Utilizar `email` como `USERNAME_FIELD`, exigindo `nome_completo` e `cpf` únicos e válidos.

## Consequências

- O esquema de autenticação atende diretamente aos requisitos de negócio e à modelagem PostgreSQL do projeto sem tabelas paralelas de perfil.
- Todo o código e pacotes externos devem referenciar `settings.AUTH_USER_MODEL` ou `get_user_model()`, nunca `django.contrib.auth.models.User`.
- O gerenciamento de criação de contas, superusuários e controle de status passa a depender de `UsuarioManager` e dos services em `core/services/auth_service.py` ([Spec 0002](../specs/0002-cadastro-e-autenticacao.md)).
