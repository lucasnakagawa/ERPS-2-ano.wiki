# DESCRIÇÃO
Efetuar o cadastro de alunos no sistema

# ATORES
Secretária

# PRÉ-CONDIÇÕES
- Cadastro de disciplina

# FLUXO PRINCIPAL
1. Usuário acessa o cadastro de alunos
2. Sistema exibe os alunos já cadastradas (exibir todos os campos do cadastro)
3. Usuário seleciona opção "INCLUIR"
4. Sistema exibe a tela de cadastro de alunos, com os seguintes campos: NOME, TURNO, ANO, DISCIPLINA
5. Usuário preenche todos os campos e clica em "SALVAR"
6. Sistema valida as informações de acordo com as regras:
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso"
# FLUXO ALTERNATIVOS

# FLUXO ALTERNATIVO
- Nome do aluno duplicado
- Sistema valida regra de negócio RN1
- Sistema exibe mensagem "Já existe aluno com os mesmos dados"

# ESTRUTURA DE DADOS
- NOME
- TURNO 
- ANO
- DISCIPLINA

# REGRAS DE NEGÓCIO
(RN1) Validar o nome do aluno
- O sistema não deve permitir o cadastro de aluno com os dados já existente