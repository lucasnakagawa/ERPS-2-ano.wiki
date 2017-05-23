# DESCRIÇÃO
Efetuar o cadastro de professores no sistema

# ATORES
Secretária

# PRÉ-CONDIÇÕES
- Cadastro de turma
- Cadastro de disciplina

# FLUXO PRINCIPAL
1. Usuário acessa o cadastro de professores
2. Sistema exibe os professores já cadastrados (exibir todos os campos do cadastro)
3. Usuário seleciona opção "INCLUIR"
4. Sistema exibe a tela de cadastro de professores, com os seguintes campos: NOME, TURNOS, ANO, DISCIPLINA
5. Usuário preenche todos os campos e clica em "SALVAR"
6. Sistema valida as informações de acordo com as regras: RN1
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso"

# FLUXO ALTERNATIVOS
- Nome do professor duplicado
- Sistema valida regra de negócio RN1
- Sistema exibe mensagem "Já existe professor com o mesmo dados"

# ESTRUTURA DE DADOS
- NOME
- TURNOS 
- ANO 
- DISCIPLINA

# REGRAS DE NEGÓCIO
(RN1) Validar os dados do professor
- O sistema não deve permitir o cadastro de professor com os dados já existente