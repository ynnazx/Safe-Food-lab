# ADR 0001: MVT com camada de service e views baseadas em `View`

- **Status:** Proposto
- **Data:** 2026-12-02

## Contexto

No Django, regras de negócio frequentemente se espalham entre views, forms, models e signals, dificultando testes isolados, manutenção e reutilização em diferentes interfaces (web, API e Django Admin).

Generic views (`ListView`, `CreateView`, etc.) e views baseadas em função reduzem código inicial, mas escondem o fluxo em heranças implícitas ou misturam controle HTTP com regras de domínio.

## Decisão

O projeto adota o padrão **MVT com camada de service**:
- Toda regra de negócio, validação de domínio e consulta ao ORM fica em `core/services/`, sem receber `request` nem retornar `HttpResponse`.
- Toda view é uma classe que herda diretamente de `django.views.View`, implementando apenas os métodos HTTP necessários e delegando aos services.
- `ModelForm.save()` não é utilizado; formulários validam apenas formato de entrada.

As regras detalhadas de cada camada estão em [`docs/arquitetura.md`](../arquitetura.md) e na [Spec 0001](../specs/0001-fundacao-e-banco.md).

## Consequências

- As regras de negócio podem ser testadas diretamente nos services, sem cliente HTTP.
- Views, endpoints e Django Admin compartilham exatamente o mesmo comportamento de domínio.
- Há maior volume de código explícito nas views para conversão de exceções de domínio (`NegocioError`) em respostas HTTP e tratamento de formulários.
