# Controle de banco de horas da equipe

Automação que acompanha as marcações de ponto de uma equipe de atendimento e cobra, todos os dias úteis, a correção das que estão incompletas.

> **Sobre os dados:** todos os exemplos deste projeto são fictícios ("Colaborador 1", "Unidade A"). Não há nomes, matrículas, horários, e-mails nem qualquer informação real de pessoas ou de empresas.

## O problema

Em uma equipe de atendimento com escala de turnos, as marcações de ponto precisam estar completas para fechar o banco de horas. Marcações em número ímpar (por exemplo, entrada sem saída) ficam pendentes, e cobrar cada pessoa à mão, todos os dias, consome tempo da liderança e costuma ser esquecido.

## A solução

Uma rotina agendada que roda de segunda a sexta, de manhã cedo (horário de Brasília), e não envia nada em feriado nacional:

1. Abre o painel do sistema de ponto e lista todas as marcações ímpares ainda pendentes.
2. Descobre o contato de cada pessoa no diretório corporativo.
3. Envia um e-mail de cobrança, com texto aprovado antes pela liderança.
4. Repete todos os dias, para quem ainda não corrigiu, até a pendência sumir do painel.

## Exemplo (dados fictícios)

| Colaborador | Unidade | Dia | Marcações | Situação |
|---|---|---|---|---|
| Colaborador 1 | Unidade A | 10/12 | 3 | Pendente: cobrança enviada |
| Colaborador 2 | Unidade B | 10/12 | 1 | Pendente: cobrança enviada |
| Colaborador 3 | Unidade A | 09/12 | 3 | Corrigido: sai da lista |

## Decisões de projeto

- **Dados mínimos:** nenhuma senha, código de verificação ou e-mail real é guardado no repositório.
- **Cobrança sempre completa:** a rotina trata todas as pendências do painel, não só as do dia anterior.
- **Calendário respeitado:** feriado nacional não gera cobrança.
- **Registro de decisões:** cada regra definida pela liderança fica anotada, com data, num cofre de notas.

## Situação

Em desenvolvimento. A rotina de cobrança de marcações ímpares já está definida; os próximos passos são o controle de saldo, horas extras e compensações de cada pessoa.

## O que este projeto mostra

Automação de um processo de gestão que antes era manual, definição de regras de negócio com a liderança, cuidado com a privacidade dos dados e uso de IA como apoio na construção.
