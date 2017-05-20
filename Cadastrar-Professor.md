### NOME
Cadastrar professor 

### DESCRIÇÃO
Efetua o cadastro dos professores 

### ATORES
1. Secretária 

2. Administrador

3. Professor


### PRÉ-CONDIÇÕES
1. O Professor precisa necessariamente ter concluído a Graduação; Pós Graduação; Mestrado ou Doutorado.

2. Documentos do Professor precisam estar em ordem e apresentado no ato do cadastramento/contratação.
          
          1.1 CPF

          1.2 RG 

          1.3 Diploma do Ensino Médio 
          
          1.4 Diploma da Graduação; Pós Graduação; Mestrado ou Doutorado.

          1.5 Comprovante de Residência

          1.6 Carteirinha de Vacinação

          1.7 Certidão de Nascimento 

          1.8 Título de Eleitor


### FLUXO PRINCIPAL

1. Secretária clica na aba cadastro de professores.

2. Secretária preenche os dados do professor.

3. Secretária preenche as turmas, cuja qual professor irá atuar dando aula.

4. Secretária finaliza cadastro e clica na aba Fechar.



### FLUXOS ALTERNATIVOS

**(A1){Fluxo alternativo}**

1. Se precisar fazer alterações, é necessário a aprovação do administrador.
             
            1.1 Secretária atualiza as informações do professor.

            1.2 Email automático é enviado ao administrador.

            1.3 Administrador clica no link do email e confirma as alterações.

            1.4 Administrador clica na aba Fechar.

### ESTRUTURA DE DADOS 

**(Estrutura)**

1. Nome

2. Data de Nascimento

3. RG

4. CPF

5. Endereço

6. Turma correspondente 

7. Quantidade de turmas

8. Área de Profissão 

### REGRAS DE NEGÓCIO

(RN1){Regra de negócio 1}

1. Os professores são organizados numa sequência numeral crescente, cujo números são por ordem de cadastramento.