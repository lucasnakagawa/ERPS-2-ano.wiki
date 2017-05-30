# DESCRIÇÃO
Transfere o aluno para outra turma

# ATORES
Funcionário da secretaria

# PRÉ-CONDIÇÕES
- Cadastrar aluno
- Cadastrar turma

# FLUXO PRINCIPAL
1. Usuário acessa tela de transferência de turma
2. Sistema mostra a seleção de turmas
3. Usuário seleciona turma desejada
4. Sistema vai exibir alunos já enturmados naquela turma (se houver)
5. Usuário seleciona consulta de alunos
6. Sistema exibe tela de consulta de alunos daquele curso
7. Usuário seleciona aluno(s) a serem enturmados e clica no botão enturmar
8. Validar RN1 (Validar limite de alunos por turma)
9. Sistema fecha a tela de consulta de alunos
10. Sistema vai atualizar a tela de enturmação 13.Sistema atualiza o total de alunos matricula

# FLUXO ALTERNATIVOS
****(Fluxo alternativo)****
1. (Passo 1)
2. (Passo 2)
3. (Passo 3)

# ESTRUTURA DE DADOS
****(Estrutura)****
1. (Campo 1)
2. (Campo 2)
3. (Campo 3)

# REGRAS DE NEGÓCIO
**(RN1) Validar limite de alunos por turma**
- Sistema deve consultar o limite de alunos por turma
- Se o limite for ultrapassado, o aluno vai ser transferido para próximo ano