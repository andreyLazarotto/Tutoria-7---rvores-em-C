Tutoria 7 - Árvores em Linguagem C
Nome do aluno

Andrey Adrian Lazarotto

Descrição da atividade

Nesta atividade foram desenvolvidos programas em Linguagem C utilizando árvores binárias de busca. Os exercícios tiveram como foco o uso de structs, ponteiros, alocação dinâmica de memória e funções separadas para organizar melhor o código.

Durante a atividade foram implementadas operações como inserção, busca, contagem de nós, cálculo de altura, remoção de elementos e comparação entre diferentes métodos de busca.

Exercícios concluídos
Exercício 1 - Cadastro de alunos em árvore binária de busca.
Exercício 2 - Contagem de nós, folhas, nós com dois filhos e altura da árvore.
Exercício 3 - Busca do menor e do maior valor da árvore.
Exercício 4 - Remoção de nós da árvore.
Exercício 5 - Comparação entre busca sequencial e busca em árvore.

Como compilar e executar

Entre na pasta do exercício desejado e execute os comandos:

gcc main.c -o programa
./programa

No Windows:

gcc main.c -o programa.exe
programa.exe
Dificuldades encontradas

A parte mais trabalhosa foi entender a manipulação dos ponteiros e a remoção de nós da árvore, principalmente quando o nó possui filhos. Também foi importante organizar o programa em várias funções para deixar o código mais fácil de entender.

Exercício 3

O menor valor de uma árvore binária de busca sempre fica no nó mais à esquerda, enquanto o maior valor fica no nó mais à direita. Por isso, não é necessário percorrer toda a árvore para encontrar esses valores, basta seguir pelos lados correspondentes até o último nó.

Respostas do Exercício 5
Qual busca fez menos comparações?

A busca na árvore realizou menos comparações do que a busca sequencial.

A árvore sempre será melhor?

Não. Em alguns casos a árvore pode ficar desorganizada e perder desempenho, ficando parecida com uma lista encadeada.

O que acontece se os valores forem inseridos já ordenados?

A árvore tende a ficar desbalanceada, aumentando a quantidade de comparações necessárias durante as buscas.

Como uma árvore balanceada ajudaria?

Uma árvore balanceada mantém uma distribuição mais uniforme dos nós, diminuindo sua altura e tornando as buscas mais rápidas.