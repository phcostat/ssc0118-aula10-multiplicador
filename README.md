# Aula 10 — Multiplicador de 4 bits

Projeto prático da disciplina **SSC0118 — Sistemas Digitais** (ICMC-USP), desenvolvido no Intel Quartus Prime para a placa DE0-CV (Cyclone V 5CEBA4F23C7).

## O que o circuito faz

Multiplicador de palavras de 4 bits com sinal (magnitude + bit de sinal), construído com bloco elementar de multiplicação reutilizável (circuitoMultiplicacao), com entradas, resultado e sinais exibidos em displays de 7 segmentos e LEDs.

## Arquivos

- `Aula10.bdf`
- `Aula10.qpf`
- `Aula10.qsf`
- `aula04.bdf`
- `aula04.bsf`
- `circuitoMultiplicacao.bdf`
- `circuitoMultiplicacao.bsf`
- `relatorio.txt`
- `README.md` — este arquivo
- `.gitignore` — ignora arquivos gerados pelo Quartus

O relatório completo da aula, com objetivo, lógica utilizada e mapeamento de pinos, está em [`relatorio.txt`](relatorio.txt).

## Como abrir

Abra o arquivo `.qpf` no Quartus Prime, compile o projeto e grave na placa DE0-CV. Os arquivos gerados de compilação (`db/`, `output_files/` etc.) não são versionados.

## Autor

Pedro Henrique Costa Teixeira — graduando em Ciências de Computação no ICMC-USP.
