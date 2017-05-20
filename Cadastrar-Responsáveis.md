### NOME
Cadastrar responsáveis.

### DESCRIÇÃO
Efetua o cadastro dos responsáveis pelos alunos matriculados.

### ATORES

1. Secretária

2. Administrador  

3. Responsável


### PRÉ-CONDIÇÕES
1. O responsável deve ser maior de 18 anos.

2. O responsável deve estar com os documentos em ordem. 

         1.1 CPF

         1.2 RG

         1.3 Certidão de Casamento

         1.4 Comprovante de Residência   


### FLUXO PRINCIPAL

1. Secretária clica na aba cadastro.

2. Secretária preenche os dados do responsável.

3. Secretária finaliza cadastro e clica na aba fechar.


### FLUXOS ALTERNATIVOS

**(A1){Fluxo alternativo}**

1.Se necessário alguma alteração de responsável ou responsável financeiro:

         1.1 Somente o administrador terá permissão de confirmação.
         
         1.2 Secretária realiza as alterações.

         1.2 Email automático é enviado para o administrador.

         1.3 Administrador confirma as alterações e clica em finalizar.

### ESTRUTURA DE DADOS 

**(Estrutura)**

1. Nome do responsável

2. Nome do aluno

3. Data de Nascimento

4. Grau de Parentesco

5. RG

6. CPF 


### REGRAS DE NEGÓCIO

(RN1){Regra de negócio 1}

1. Já passado do prazo de pagamento, boleto só poderá ser emitido pela agência de cobrança.
      1.1 Telefone da Agência de Cobrança XXXXX : XXXX - XXXX
