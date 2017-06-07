# DESCRIÇÃO
Agenda a avaliação

# ATORES
- Professor

# PRÉ-CONDIÇÕES
- Cadastrar aluno
- Cadastrar turma

# FLUXO PRINCIPAL
1. Usuário acessa a tela de agendamento
2. Sistema mostra calendário
3. Usuário seleciona data e horário desejada
4. Validar RN1 (Validar data e horário)
5. Usuário clica no botão confirmar
6. Sistema atualiza as datas de avaliação

# FLUXO ALTERNATIVOS
**Fluxo alternativo - Passo 3**
- Usuário agenda 2ª chamada

**Fluxo alternativo - Passo 5**
- Após clicar no botão confirmar e usuáiro identificou erro, ele pode voltar e corrigir

# ESTRUTURA DE DADOS
- DATA
- HORA

# REGRAS DE NEGÓCIO
**(RN1) Validar data e horário**
- Sistema não deve permitir agendamento duplicado
- Sistema não deve permitir agendar na data e horário passado e no feriado
- Sistema permite agendamento se a data atual for no mínimo 2 semanas antes da avaliação