### NOME
Ficha Financeira.

### DESCRIÇÃO
Manter a ficha financeira dos alunos.

### ATORES

1. Responsável financeiro

### PRÉ-CONDIÇÕES
1. Não existe nenhuma pré-condição para este método. 

### FLUXO PRINCIPAL

1. Usuário clica no aluno ao qual deseja gerar mensalidades/ manter a ficha financeira, etc;

2. Usuário clica na opção Ficha Financeira;

3. Usuário escolhe se quer Gerar Mensalidade, Alterar Mensalidade ou Abrir Ficha Financeira;

4. Se o usuário escolher as duas primeiras opções, ele deve escolher se deseja imprimir o carnê do aluno ou se deseja enviá-lo por e-mail;

5. Usuário confirma atualizações e finaliza o processo. 

### FLUXOS ALTERNATIVO
(A1) Se o aluno for menor de idade, ao clicar nele. Em sua página terá a opção Responsável, dentro da opção Responsável, terá a aba Ficha Financeira. Será feita o mesmo método do Fluxo Principal.

(A2) Caso os usuários da secretaria não efetuem a inclusão das mensalidades durante o processo de enturmação, os usuários do departamento financeiro podem executar este processo neste método. 

(A3) Se o aluno for bolsista, na Estrutura de Dados, complementar com Tipo da Bolsa, Descrição, e Valor da Bolsa.

### ESTRUTURA DE DADOS 

**(Estrutura)**

1. Nome do aluno/ Nome responsável financeiro;

2. Ficha financeira do aluno;

3. Alterar, incluir ou excluir Ficha Financeira. 

### REGRAS DE NEGÓCIO

(RN1) A mensalidade deve ser gerada de forma anual para cada aluno.

(RN2) A mensalidade deve ser gerada de forma igual para todos os alunos referente ao valor do seu curso. Exceto aos alunos bolsistas, sendo assim: O sistema deve automaticamente gerar o valor correto da mensalidade de bolsista.

(RN3) Se passado do vencimento, quando o usuário for abrir o link do boleto. Aparecerá uma mensagem de "Boleto não encontrado" e o número de telefone da Agência de Cobrança.
