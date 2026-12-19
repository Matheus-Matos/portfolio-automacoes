# Acompanhamento semanal de pendências

Rotina semanal que transforma uma planilha de pendências de atendimento em uma análise por colaborador, por convênio e por motivo, e envia a cada pessoa um retorno individual comparando com a semana anterior.

> **Sobre os dados:** todos os números e nomes abaixo são fictícios. O projeto real usa dados internos de uma empresa de saúde, que não são publicados.

## O problema

Todo início de semana chega uma planilha com as pendências de atendimento das unidades. Ler a planilha, separar por pessoa, comparar com a semana anterior e avisar cada colaborador, tudo à mão, leva tempo e varia conforme quem faz.

## A solução

Um fluxo fixo, executado toda segunda-feira à tarde:

1. Localizar e baixar a planilha da semana no ambiente compartilhado da equipe.
2. Analisar por **colaborador**, por **convênio** e por **motivo**, destacando as pendências antigas (22 dias ou mais).
3. Comparar com a nota da semana anterior.
4. Enviar um e-mail individual a cada colaborador ativo, com a liderança em cópia, destacando os casos de maior valor em R$.
5. Salvar os dados e criar a nota da semana, no mesmo formato das anteriores.

**Regra de ouro:** não inventar dados. Se o acesso falhar ou a planilha não for encontrada, nada é enviado e a liderança é avisada.

## Exemplo de uma nota semanal (dados fictícios)

Total da semana: 100 pendências, R$ 20.000,00. Com 22 dias ou mais: 30 pendências, R$ 6.000,00.

| Colaborador | Unidade | Pend. total | R$ total | Pend. 22+ | R$ 22+ |
|---|---|---|---|---|---|
| Colaborador 1 | Unidade A | 30 | 7.000,00 | 6 | 900,00 |
| Colaborador 2 | Unidade A | 20 | 4.500,00 | 5 | 1.200,00 |
| Colaborador 3 | Unidade B | 15 | 3.000,00 | 3 | 700,00 |

| Convênio | Pendências |
|---|---|
| Convênio X | 25 |
| Convênio Y | 18 |
| Convênio Z | 9 |

## Como está organizado

- Um cofre de notas com o **fluxo semanal**, um **mapa mental** do processo e uma nota por semana.
- Cada semana compara apenas com a nota anterior, sem reler os arquivos brutos.
- Regras definidas pela liderança ficam registradas com a data.

## O que este projeto mostra

Análise de dados de planilhas, rotina semanal automatizada com revisão humana, comunicação objetiva com a equipe e cuidado para não expor dados reais.
