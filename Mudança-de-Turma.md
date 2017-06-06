### NOME
Mudança de turma.

### DESCRIÇÃO
Efetua a mudança de turma dos alunos. 

### ATORES
1. Secretária.

2. Administrador.

### PRÉ-CONDIÇÕES
1. Secretária deve cancelar a enturmação anterior do aluno;

2. Secretária deve cancelar as mensalidades vinculadas do aluno.

### FLUXO PRINCIPAL
1. Secretária ou Administrador clica na aba Turmas;

2. Dentro da aba Turmas, o usuário clica no aluno que irá mudar de turma (sendo pedido do administrador ou do próprio aluno);

3. Usuário seleciona a opção Mudar de Turma;

4. Usuário seleciona a turma desejada e finaliza o processo. 

### FLUXOS ALTERNATIVOS
(A1) Se a turma somar 56 alunos, incluindo este selecionado. Exibir mensagem de "Quantidade de alunos permitidos foi ultrapassado". 

(A2) Gerar Mensalidades:
         
              1.1 Secretária clica na aba Gerar Mensalidade;

              1.2 Secretária clica em Imprimir Carnê ou clica na aba Enviar E-mail;

              1.3 Secretária finaliza o processo e clica em Ok.

(A3) Usuário deve escolher se deseja imprimir o carnê do aluno ou se deseja enviá-lo por e-mail.

### ESTRUTURA DE DADOS 
1. Turma atual; 

2. Código da turma atual;

3. Turma Futura;

4. Código da turma futura;

5. Nome do aluno. 
