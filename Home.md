# Bem-vindo à wiki do sistema Matrícula-Coordenador!

Esta wiki servirá para documentarmos todas as sprints realizadas durante o desenvolvimento deste projeto.

Este é um projeto que visa a automação do processo de matrícula feito pelo coordenador para as disciplinas que precisam de um requerimento de matrícula.

# Construção do sistema 

O sistema visa automatizar o processo de comunicação entre o aluno e o coordenador reduzindo o dispêndio de ambos em prol da aceleração no atendimento e, consequentemente,  aumentar a eficácia do mesmo. Isso ocorre devido uma das maiores dores enfretadas atualmente pelo coordenador é a de atender uma grande quantidade de alunos em época de matrícula.

Esse servirá para facilitar o coordenador ter um controle maior da fila de espera em período de matriculas abertas para adesão em matérias. Esse controle será voltado para colocar em ordem através das prioridades como: aluno em condição; calouros; entre outros. Além disso, haverá uma forma mais rápida e eficiente de atendimento de duvidas, evitando que ambos tenham que realizar um encontro presencial. 

Para o aluno, este sistema irá facilitar a entrada na lista sem precisar ter que madrugar no departamento um dia antes para ser um dos primeiros na lista. Além disso, facilita que este tire duvidas relacionadas ao curso sem a necessidade de um encontro presencial e de ajeitar o horário para o atendimento com o coordenador.



# Exemplificando história de usuário
![diagrama caso de uso matricula-coordenador atualizado](https://user-images.githubusercontent.com/16765105/48033171-68130180-e141-11e8-8ae7-c4025fa24685.png)

# Configuração de Branchs e Commits

##### Branchs

O desenvolvimento de toda _Feature_ deverá ser executado dentro de uma branch separada com o nome seguindo a seguinte regra: `us<numero do card>_<breve descrição da user storie>`.

Como Exemplo: `us01_autenticao_usuario`

##### Commits

Os commits deverão seguir o seguinte padrão: `card #<numero> #<numero>,... : Descrição do commit`

Como Exemplo: `git commit -m 'card #1 #2 #3: correção do erro #23 relativo a não enviar o email no cadastro'`

