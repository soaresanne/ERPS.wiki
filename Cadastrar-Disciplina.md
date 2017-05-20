### NOME
Cadastrar disciplina

### DESCRIÇÃO
Efetua o cadastro de disciplinas

### ATORES
1. Secretária 

2. Administrador 


### PRÉ-CONDIÇÕES
1. Não pode haver o mesmo nome de disciplina.

3. Não pode haver mais que um professor cadastrado para uma mesma disciplina. 
### FLUXO PRINCIPAL

1. Secretária clica na aba cadastrar. 

2. Secretária digita o nome da Disciplina.

3. Secretária digita o número das turmas correspondentes.

3. Secretária digita o nome do Professor.

4. Secretária clica na aba finalizar e confirma os dados.


### FLUXOS ALTERNATIVOS

**(A1){Fluxo alternativo}**

1. Deve conter uma aba de alteração do Professor cadastrado na disciplina:

        1.1 Alteração do Professor só poderá ser feita pelo Administrador.

        1.2 Administrador faz login e altera os dados.

        1.3 Mensagem de confirmação de senha aparece na tela.

        1.4 Administrador confirma e finaliza cadastramento.


### ESTRUTURA DE DADOS 

**(Estrutura)**

1. Nome da Disciplina 

2. Turmas correspondentes 

3. Nome do Professor 


### REGRAS DE NEGÓCIO

(RN1){Regra de negócio 1}

1. As disciplinas são organizadas numa sequência numeral crescente, cujo números são por ordem de cadastramento.