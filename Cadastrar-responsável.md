# DESCRIÇÃO
Efetuar o cadastro de responsáveis no sistema

# ATORES
Secretária

# PRÉ-CONDIÇÕES
- Cadastro de aluno

# FLUXO PRINCIPAL
1. Usuário acessa o cadastro de responsáveis
2. Sistema exibe os responsáveis já cadastrados (exibir todos os campos do cadastro)
3. Usuário seleciona opção "INCLUIR"
4. Sistema exibe a tela de cadastro de responsáveis, com os seguintes campos: NOME DO RESPONSÁVEL, NOME DO DEPENDENTE
5. Usuário preenche todos os campos e clica em "SALVAR"
6. Sistema valida as informações de acordo com as regra RN1
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso"

# FLUXO ALTERNATIVOS
- Nome do responsável duplicado
- Sistema valida regra de negócio RN1
- Sistema exibe mensagem "Já existe responsável com os mesmos dados"

# ESTRUTURA DE DADOS
- NOME DO RESPONSÁVEL
- NOME DO DEPENDENTE

# REGRAS DE NEGÓCIO
(RN1) Validar os dados do responsável
- O sistema não deve permitir o cadastro de responsável com os dados já existente