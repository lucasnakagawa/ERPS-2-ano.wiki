# DESCRIÇÃO
Efetuar cadastro de disciplinas no sistema

# ATORES
Secretária

# PRÉ-CONDIÇÕES
- Cadastro de professor
- Cadastro de turma

# FLUXO PRINCIPAL
1. Usuário acessa o cadastro de disciplina
2. Sistema exibe as disciplinas já cadastradas (exibir todos os campos do cadastro)
3. Usuário seleciona opção "INCLUIR"
4. Sistema exibe a tela de cadastro de disciplinas, com os seguintes campos: NOME, SIGLA
5. Usuário preenche todos os campos e clica em "SALVAR"
6. Sistema valida as informações de acordo com as regras: RN1
7. Sistema exibe mensagem de sucesso "Disciplina salva com sucesso"

# FLUXO ALTERNATIVOS
- Nome da disciplina duplicado
- Sistema valida regra de negócio RN1
- Sistema exibe mensagem "Já existe disciplina com o mesmo nome"

# ESTRUTURA DE DADOS
****(Estrutura)****
- NOME
- SIGLA

# REGRAS DE NEGÓCIO
(RN1) Validar o nome da disciplina
- O sistema não deve permitir o cadastro de disciplina com um nome já existente