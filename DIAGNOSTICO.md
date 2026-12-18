# Diagnóstico

<!-- Preencha cada seção abaixo. Não renomeie nem remova os títulos: a correção é automática
     e procura exatamente estes títulos. Comentários como este são ignorados. -->

## Agente e modelo

Claude Code com o modelo Claude Opus 4.8.

## Trecho do log entregue ao agente

Trecho do job `test` falhado do GitHub Actions

```
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
E         Left contains 1 more item:
E         {'2026-03-02': 4990}
E         Right contains 1 more item:
E         {'2026-03-01': 4990}

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja
========================= 1 failed, 6 passed in 0.02s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente

Um bug de fuso horário no arquivo de relatório, dado que a função `data_do_pedido` usava uma função de datetime com timestamp sem informar fuso, aí o Python converte esse timestamp para o fuso local da máquina. Pra testes locais isso funcionava, mas como a pipeline de CI roda em UTC, então o mesmo pedido das 01:30 UTC do dia 02/03 era contado no dia 02/03 em vez de 01/03, e a data mudava a partir do fuso de quem rodava.

## A causa estava certa?

Sim, reproduzi isso localmente colocando o fuso dos teste spara UTC e a mesma falha ocorreu. Depois das correções executei a mesma coisa e os testes passaram

## Correção aplicada

Em `loja/relatorio.py`, o timestamp ficou definido sempre no fuso da loja:

```python
from zoneinfo import ZoneInfo

FUSO_LOJA = ZoneInfo("America/Fortaleza")

def data_do_pedido(criado_em: int) -> str:
    return datetime.fromtimestamp(criado_em, tz=FUSO_LOJA).date().isoformat()
```
