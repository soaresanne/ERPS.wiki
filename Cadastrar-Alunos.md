
### NOME
Cadastrar aluno.

### DESCRIÇÃO
Efetua o cadastro de alunos.

### ATORES
1. Secretária.

2. Aluno.

3. Administrador.


### PRÉ-CONDIÇÕES
1. Documentos dos responsáveis, se o aluno for menor de idade:
       
       1.1 CPF;

       1.2 RG;

       1.3 Certidão de Casamento;

       1.4 Comprovante de Residência.


2. Documentação do aluno necessita estar em ordem e apresentado no ato do cadastro/matrícula do aluno.
       
       1.1 CPF

       1.2 RG 

       1.3 Diploma do Ensino Médio 

       1.4 Comprovante de Residência

       1.5 Carteirinha de Vacinação

       1.6 Certidão de Nascimento 

       1.7 Título de Eleitor 


### FLUXO PRINCIPAL

1. Secretária clica na aba cadastro.

2. Secretária preenche os dados de acordo com os documentos apresentados.

3. Secretária imprime comprovante de matrícula/cadastro.

4. Secretária confirma os dados e finaliza o cadastro.

5. Secretária clica na aba Fechar.


### FLUXOS ALTERNATIVOS

**(A1){Fluxo alternativo}**

1. Caso precise de alteração no cadastro do aluno: 

       1.1 Administrador autorizado a fazer alterações faz login com o seu usuário. 

       1.2 Administrador faz as alterações necessárias.

       1.3 Administrador confirma as alterações.

       1.4 Mensagem de confirmação aparece e usuário Administrador digita sua senha novamente.

       1.5 Finaliza e clica na aba Fechar. 
      


### ESTRUTURA DE DADOS 

**(Estrutura)**

1. Aluno

        1.1 Nome

        1.2 Data de Nascimento

        1.3 Endereço

        1.4 Telefone Residencial e Celular 

        1.5 Número do RG

        1.6 Número do CPF 
  
        1.7 Curso

        1.8 Ano de Início - Previsão de Término

        1.9 Bolsista SIM () NÃO ()

        1.10 Tipo da bolsa


### REGRAS DE NEGÓCIO

(RN1){Regra de negócio 1}

1. Os alunos são organizados numa sequência numeral crescente, cujo números são por ordem de cadastramento.
