INSTITUTO FEDERAL DO PARANÁ - CAMPUS PINHAIS
DESENVOLVIMENTO WEB - PROF. EDUARDO TIEPPO
ATIVIDADE PRÁTICA SUPERVISIONADA

1 de 3
INSTITUTO FEDERAL
Paraná
Campus Pinhais

ATIVIDADE PRÁTICA SUPERVISIONADA (APS)

INFORMAÇÕES BÁSICAS

Carga-horária: 4 horas-aula
Data: 26/04/2025 (Aula 06)
Conteúdo: Recuperação contínua abordando aspectos básicos da linguagem PHP.
Metodologia: Desenvolvimento de exercícios e atividade prática revisitando conteúdos previamente

abordados.

Forma de avaliação e
entrega:
Entrega digital, por e-mail (eduardo.tieppo@ifpr.edu.br) ou diretório de arquivos,
através de arquivo(s) contendo a resolução da atividade proposta.

Data da entrega: 09/05/2025 (Aula 7)

INSTRUÇÕES

Leia atentamente o cenário descrito abaixo contendo a descrição de um problema aderente à Web Front-end e aspectos
básicos de Web backend. No cenário, há uma descrição do ambiente e do problema a ser resolvido através de um
produto de software a ser executado em ambiente Web, incluindo restrições de entrada dos dados a serem
processados, e aspectos desejados na saída para o usuário.
Depois, vá até a seção Atividade e desenvolva as atividades solicitadas de desenvolvimento abordando o cenário
descrito.

CENÁRIO

A sua professora, a senhorita Isabella Fernandes Pinto Rocha,
resolveu lhe contratar para implementar um pequeno
controle de notas dos alunos dela.
A professora IFPR gostaria de um sistema onde fosse possível
informar um número variável de alunos e de avaliações.
Depois, a professora Isabella gostaria que o sistema mostrasse
um relatório em formato de tabela com a data de geração do
relatório, e contendo:
• os alunos e notas das avaliações informadas;
• a média de cada aluno; e
• a situação de cada aluno (aprovado ou reprovado).

INSTITUTO FEDERAL DO PARANÁ - CAMPUS PINHAIS
DESENVOLVIMENTO WEB - PROF. EDUARDO TIEPPO
ATIVIDADE PRÁTICA SUPERVISIONADA

2 de 3
INSTITUTO FEDERAL
Paraná
Campus Pinhais

ATIVIDADE

Faça uma página (HTML ou PHP) que permita que a professora insira quantos alunos ela possui e quantas
avaliações (quantas notas) cada aluno possui e confirme.

Ao confirmar, obtenha a quantidade N de alunos e a quantidade X de avaliações informadas e gere em tempo
de execução (utilizando Javascript) um formulário dinâmico com N linhas e X colunas (além da coluna dos
alunos), onde:
- cada linha representa um aluno;
- cada coluna representa uma avaliação;
- as células permitem a entrada de dados do nome dos alunos e as notas obtidas por eles em cada
avaliação.
- cada linha ainda possui um botão (<button> ou similar) que permite excluir a linha em questão.
- Idealmente, tome os cuidados necessários com HTML semântico e validação durante a construção
do formulário.

INSTITUTO FEDERAL DO PARANÁ - CAMPUS PINHAIS
DESENVOLVIMENTO WEB - PROF. EDUARDO TIEPPO
ATIVIDADE PRÁTICA SUPERVISIONADA

3 de 3
INSTITUTO FEDERAL
Paraná
Campus Pinhais
O formulário deverá, através de um botão de envio, enviar os dados (alunos e suas notas) para uma página
(PHP) que receba e mostre tais dados, contendo:
- Um cabeçalho, com a data do relatório; (use date('d/m/Y');)
- Uma linha para cada aluno, mostrando suas notas em cada avaliação;
- Uma coluna (a penúltima) mostrando a média do aluno;
- Uma coluna (a última) mostrando se o aluno está ou não aprovado, sendo considerado aprovado o
aluno que possuir média igual ou superior a 70.

Opcionalmente:
• Siga os modelos de telas expostos acima. Porém, se desejar,
sugira e utiliza outra estrutura de tela. Como exemplo, a
adição de novas linhas/colunas na tabela pode ser realizada
uma a uma através de um botão específico para esse fim.
Obrigatoriamente:
• Passe os alunos e as notas em um único array.
- Como dica, no exemplo abaixo, um laço de repetição atribui
nomes como notas[0][Aluno], notas[1][Aluno],
notas[2][Aluno], etc., para cada <input> criado
automaticamente para os N alunos, onde N é uma variável
recebida do formulário (via Javascript) contendo a
quantidade de alunos e utilizada como contador em um laço
de repetição que crie as linhas da tabela de entrada:
name="notas['+N+'][Aluno]"
• Para visualizar os dados do array recebido facilmente, utilize:
echo "<pre>";
print_r($notas);
echo "</pre>"