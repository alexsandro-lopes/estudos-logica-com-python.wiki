# Controle de Fluxo

O controle de fluxo em Python é essencial para direcionar a execução do código, permitindo que certas partes do programa sejam executadas apenas sob determinadas condições ou repetidas várias vezes. As principais estruturas de controle de fluxo em Python são:

## Estrutura Condicional (if, elif, else)

- Permite executar um bloco de código somente se uma condição for verdadeira.
- A estrutura é composta por um "if" seguido por uma condição. Se a condição for verdadeira, o bloco de código dentro do "if" é executado. Caso contrário, o programa verifica se existem cláusulas "elif" (abreviação de "else if") com condições adicionais. Se alguma dessas condições for verdadeira, o bloco de código associado à primeira condição verdadeira "elif" é executado. Caso nenhuma das condições anteriores seja verdadeira, o bloco de código dentro de "else" (opcional) é executado.

## Estrutura de Repetição (for)

- Permite executar um bloco de código repetidamente para cada elemento de uma sequência (por exemplo, uma lista, string, tupla, etc.).
- O loop "for" itera sobre os elementos da sequência, e a cada iteração, o bloco de código associado é executado.

## Estrutura de Repetição (while)

- Permite executar um bloco de código repetidamente enquanto uma condição for verdadeira.
- O bloco de código é executado repetidamente até que a condição especificada seja falsa.

## Controle de Loop (break e continue)

- O "break" é usado para interromper um loop prematuramente, quando uma condição é atendida.
- O "continue" é usado para pular a iteração atual de um loop e passar para a próxima iteração.

## Cores no Terminal

Os códigos ANSI são uma forma de adicionar formatação de texto ao imprimir no terminal, permitindo que você altere cores de fundo, cores do texto, estilo do texto e até mesmo a posição do cursor. No Python, você pode utilizar esses códigos ANSI para adicionar cores e outros efeitos visuais ao seu texto.

Códigos ANSI para cores no terminal: Os códigos ANSI são sequências de escape que começam com o caractere de escape `\033` (também representado como `\x1b` ou `\u001b`). Eles são seguidos por um conjunto de números separados por ponto e vírgula, que especificam as propriedades de formatação. Para adicionar cores, geralmente usamos códigos ANSI que começam com `\033[`, seguidos por um número para representar a cor desejada.

Exemplo:

- `\033[31m` para cor vermelha
- `\033[32m` para cor verde
- `\033[33m` para cor amarela

Estilos de texto: Você pode usar códigos ANSI para adicionar estilos ao texto, como negrito, sublinhado e piscando. Alguns exemplos:

- `\033[1m` para negrito
- `\033[4m` para sublinhado
- `\033[5m` para piscando

Resetar a formatação: Após usar códigos ANSI para formatar o texto, é recomendado que você adicione `\033[0m` para redefinir as configurações e evitar que a formatação se aplique ao texto posterior.

**Exemplo em código:** [ex004.py](https://github.com/alexsandro-lopes/estudos-logica-com-python/blob/main/code-atividades/ex004.py)

---

[🏠 Home](Home) · ← Anterior: [Expressões em Python](Expressoes-em-Python) · Próximo → [Estrutura de Repetição - FOR](Estrutura-de-Repeticao-FOR)
