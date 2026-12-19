# Escala 5x2 com apoio de IA: estudo de caso

Estudo de caso sobre como usei uma IA (Claude) como parceira de análise para adaptar a escala de duas unidades de atendimento de uma empresa de saúde, da jornada de 44h semanais para a **escala 5x2 com 42h semanais**.

> **Sobre os dados:** este texto descreve apenas o contexto e o método. Não há nomes de pessoas, nomes de unidades, planilhas, números do dimensionamento interno nem qualquer dado real da empresa. As unidades aparecem como **Unidade A** (maior movimento, com recepção, coleta e auxiliares) e **Unidade B** (menor, com recepção/operação, coleta e uma aprendiz).

## O problema

Na virada para a 5x2 era preciso responder, para cada dia de 2027, perguntas simples de gestão: quem está de folga, quem cobre, quem abre e quem fecha a unidade. Ao mesmo tempo, a nova escala tinha de respeitar várias restrições:

- **Carga semanal:** 42h para a maioria e 36h para um cargo específico, com 1h de almoço que não conta como hora trabalhada.
- **Limite diário:** no máximo 2h extras por dia, sem ultrapassar o teto. Quando a conta não fechava, os minutos devidos viravam uma lista de pendências para o RH.
- **Dimensionamento:** a quantidade mínima de pessoas na recepção, em cada faixa de meia hora, vinha de uma planilha de atendimento do ano anterior.
- **Folgas:** fixas por dia da semana e por função, com rodízio de quem folga a cada mês. O dia de maior demanda não podia ter folga. Domingo, aprendizes, lideranças e quem abre ou fecha tinham regras próprias.
- **Rodízio de domingo:** alternância entre as pessoas que trabalham no domingo, respeitando a legislação sobre domingos de folga das mulheres.
- **Limite de dias seguidos:** ninguém podia passar de 6 dias seguidos de trabalho.
- **Horários especiais:** aprendizes com horário fixo e sem hora extra. Quando uma pessoa folgava, outra precisava abrir ou fechar a unidade.
- **Transição:** a mudança começava no meio de dezembro, com feriados, dias de unidade fechada e semanas parciais.

Tudo isso estava espalhado em planilhas, num e-mail com regras e em decisões que eu ia tomando durante o trabalho.

## Abordagem

### 1. Conferir a escala existente contra o dimensionamento

Comecei pedindo à IA que lesse a planilha de dimensionamento e comparasse a necessidade com a escala que eu já tinha montado:

1. A IA descobriu como ler a base (aba, ciclo de previsão, codificação dos dias da semana).
2. Inferiu a regra de cálculo da necessidade por meia hora (fichas de atendimento divididas por uma capacidade por pessoa, arredondadas para cima, com mínimo de 2 pessoas).
3. **Validou essa regra** contra a aba de atendimento da própria planilha, em um mês, antes de usá-la no resto do ano.
4. Cruzou, faixa por faixa, a necessidade com quem estava escalado, já descontando o almoço.

O resultado foi uma planilha de conferência que apontou, por exemplo, um horário em que um dia da semana ficava sem ninguém na recepção, aberturas e fechamentos com pessoal a menos, e dias com sobra de gente. Ela também apontou **erros na minha própria planilha** (uma coluna de necessidade que parecia usar picos de um só mês e uma contagem de escalados incorreta).

### 2. Registrar o que não foi possível conferir

A IA separou o que verificou do que não conseguiu verificar (por exemplo, semanas com folgas ainda "a definir"). Isso evitou um falso "está tudo certo" e virou minha lista de pendências.

### 3. Transformar regras de negócio em um modelo de rodízio

Passei as regras em linguagem natural, de forma incremental. A IA as converteu em um modelo de folgas por período (mensal), por unidade e por função, e depois conferiu **cada semana** contra o dimensionamento e contra as regras de carga horária.

Dois pontos de método foram importantes:

- **Contradições apareceram cedo.** Quando uma regra tornava a conta impossível, a IA mostrava a conta e propunha opções, em vez de escolher em silêncio. Foi assim que surgiram o limite de 6 dias seguidos, as semanas com domingo trabalhado e as pendências para o RH.
- **As regras novas substituíam as antigas.** Eu atualizava as regras ao longo dos dias (por exemplo, folgas fixas por setor, em vez de uma folga por pessoa). A IA refazia o modelo e eu mantive um registro do que valia.

### 4. Escala detalhada da transição (dezembro)

Para as duas unidades, gerei a escala dia a dia de dezembro, com feriados, dias de unidade fechada, horários refeitos para fechar 42h (ou 36h) e as exceções de abertura e fechamento. Cada versão veio com um resumo do que mudou e com uma lista curta de perguntas, e não com suposições.

### 5. Material de apresentação

Os resultados saíram em planilhas simples e imprimíveis: uma **escala-padrão** por unidade e um **calendário de folgas de 2027** para colar na parede, para a equipe entender sem precisar abrir a conta toda.

## Como conduzi a IA (método)

Não guardei os prompts originais ao pé da letra, então descrevo o padrão que funcionou.

- **Dar o contexto e o objetivo de uma vez:** quem sou, o que quero no fim (por exemplo, "saber sempre quem está de folga e quem cobre") e o que não pode mudar.
- **Passar as regras em texto corrido e corrigir por rodadas.** Cada nova rodada dizia explicitamente o que substituía o quê.
- **Pedir conferência, não só geração:** "confira contra o dimensionamento", "mostre onde falta".
- **Exigir que a IA diga o que não verificou** e que pergunte quando a regra for ambígua.
- **Trabalhar em cópias:** a IA não alterou minhas planilhas originais sem eu pedir.
- **Validar o cálculo antes de confiar:** a regra foi testada em um mês conhecido.

## O que a IA fez bem e onde precisei intervir

**Ajudou muito em:**
- ler e cruzar planilhas grandes, que eu levaria horas para conferir à mão;
- achar falhas de cobertura e inconsistências na minha própria escala;
- recalcular o modelo toda vez que uma regra mudava;
- apontar conflitos entre regras (carga semanal, teto diário, dias seguidos).

**Precisou de mim para:**
- decidir regras de negócio (quem tem prioridade, o que pode abrir ou fechar, o que a gestão aceita);
- confirmar fatos que a IA não tinha, como feriados e horários da semana anterior;
- validar pontos trabalhistas com o RH. A IA os listou, mas não decidiu;
- conferir se a escala era viável no dia a dia da equipe.

## Resultados e limites

- A conferência contra o dimensionamento encontrou falhas reais de cobertura na escala original e erros na planilha de partida.
- Saiu um modelo de rodízio para 2027 e uma escala detalhada de dezembro para as duas unidades, em formato simples.
- Algumas faixas ficaram sem a cobertura ideal por falta de pessoas em aberturas e fechamentos. Isso foi registrado, não escondido.
- **Limites:** o dimensionamento é de 2026 e foi usado como referência para 2027. As pendências trabalhistas dependem de validação do RH, e a regra de cálculo foi validada em um mês, não em todos. **Não medi** quanto tempo foi economizado.

## Habilidades que este projeto mostra

Modelagem de regras de negócio, análise de dados em planilhas, validação de premissas, trabalho iterativo com IA, comunicação de resultados para a equipe e atenção à privacidade dos dados.
