# Estrutura de Repetição - FOR

Em Python, existem duas estruturas principais de repetição: `while` e `for`. Ambas permitem que você execute um bloco de código várias vezes com base em uma condição ou em um conjunto de elementos.

## Estrutura de repetição com while

O `while` repete um bloco de código enquanto uma condição específica for verdadeira. Essa estrutura de repetição executa um ciclo para cada elemento do objeto que está sendo iterado. Nas vezes em que precisamos que determinada variável seja incrementado ou decrementada a cada ciclo, a forma mais simples, é gerando uma lista com a função **range()**.

Sintaxe do comando **WHILE** em Python é a seguinte:

```
while condição:
    comando_verdadeiro
```

Os comandos (ou instruções) dentro do corpo da estrutura **while** são executados (ou repetidos) ENQUANTO a condição for verdadeira (True). Quando a condição se torna falsa (False), os comandos não são executados e o programa continua depois da instrução **while**.

## Estrutura de repetição com for

O `for` é usado para percorrer uma sequência de elementos, como uma lista, tupla ou string. Ele executará um bloco de código para cada elemento na sequência.

Sintaxe do comando **FOR** em Python é a seguinte:

```
for item in range(início, fim, passo):
    item
```

Podemos usar o `break` para sair de um loop antes que a condição seja falsa, e o `continue` para pular a iteração atual e ir para a próxima.

**Exemplos em código:** [ex006.py](https://github.com/alexsandro-lopes/estudos-logica-com-python/blob/main/code-atividades/ex006.py), [ex007.py](https://github.com/alexsandro-lopes/estudos-logica-com-python/blob/main/code-atividades/ex007.py)

---

[🏠 Home](Home) · ← Anterior: [Controle de Fluxo](Controle-de-Fluxo) · Próximo → [Estruturas de Dados](Estruturas-de-Dados)
