# Introdução ao Paradigma Orientado a Objetos

Ao iniciarmos nossos estudos de Orientação a Objetos a primeira pergunta que nos fazemos é: Por que utilizar Orientação a Objetos?
Afinal, com a programação estruturada é possível representar processos com base nas estruturas estudadas e podemos modularizar nosso código à medida que ele cresce.

## Programação Estruturada x Programação Orientada a Objetos

Na programação estruturada temos os dados e as funções desassociadas. Desta forma, qualquer função poderia acessar os dados da aplicação.
Quando trabalhamos orientada a objetos os dados só podem ser manipulados pelas funções definidas para tal. Então um objeto possui os dados que podem ser manipulados e as funções que podem fazê-lo.

Quando trabalhamos com programção estruturada conseguimos trabalhar com reuso, coesão e acoplamento, assim como na orientação a objetos. Entretanto, quando aumentamos a complexidade, alguns probleminhas podem ocorrer. Vejamos:

* Reuso: podemos aplicar à programação estruturada ao utilizarmos  registros/headers/modularização. Quando falamos de reuso na orientação a objetos já é um conceito que faz parte do paradigma, ou seja, foi desenvolvido com esse propósito enquanto que na estruturada temos formas de fazer acontecer mas não é um conceito do paradigma;

* Coesão: novamente, podemos aplicar à programação estruturada ao utilizarmos  headers/modularização. Em relação à orientação a objeto temos os conceitos de classes e suas assiciações compondo a coesão como conceitos próprios do paradigma;

* Acoplamento: Podemos realizar o acoplamento na programação estruturada a partir do uso de=o acoplamento entre funções, entre funções e módulos e entremódulos. Levando em consideração os cuidados com a manutenção desse código. No paradigma orientado a objetos temos novamente o conceito de classes e suas associações sendo aplicado.

Um último ponto que devemos levar em consideração é a questão do **gap semântico** existente. O Gap semântico é a diferença entre a representação de um contexto de conhecimento em um paradigma de programação.
No caso da programação estruturada, por mais que apliquemos as estruturas de suporte, como structs e registros, para conseguir aglutinar as informações nos dados, as funções permaneceriam desassociadas. Esse gap (lacuna) de representatividade do mundo real, torna o paradigma estruturado limitado.

## Definição do Paradigma

O paradigma Orientado a Objetos é um paradigma de análise, projeto e programação de sistemas de software baseado na composição e na interação entre diversas unidades de software chamadas de objetos. Trata-se da representação computacional mais próxima da forma como os humanos expressam coisa da vida real[1]

[1]JUNIOR, Dilermando; NAKAMITI, Gilberto; ENGELBRECHT, An. Algoritmos e Programação de Computadores. Elsevier Brasil, 2012.

## Linguagens de programação orientadas a objetos

Para implementar o paradigma Orientado a Objetos(POO) devemos utilizar linguagens de programação que dêem suporte à implementação das características (conceitos) do paradigma.
A linguagem Smaltalk foi a primeira linguagem orientada a objeto, foi desenvolvida por Allan Kay em 1970. Outras linguagens que suportam a orientação a objetos são: C++, PHP, Python, Java, Ruby, C#

## Pilares da Orientação a objetos

Os principais pilares da Orientação a objeto são:
* Abstração;
* Encapsulamento;
* Herança;
* Polimorfismo.

A **abstração** nada mais é do que a capacidade de  refletir o mundo real dentro do contexto necessário ao problema. Esse pilar permite que possamos generalizar e assim modelar nossos conceitos a partir de classes refletindo o estado e o comportamento dos objetos.

O **encapsulamento** é a capacidade que temos de esconder a complexidade do código. Assim, se eu preciso de um comprimido, enquanto paciente, preciso apenas do comprimido pronto, não preciso saber todos os detalhes de como foi feito, quem fez, proporções de tudo, por exemplo. Desta forma, ao encapsular controlamos a visibilidade/acesso do código.

A **herança** nos permite realizar o reuso com a possibilidade de especializar  entidades. Desta forma se uma entidade "é um tipo" de outra não preciso redefinir todas as características. O conceito permite que a entidade especializada absorva as características e comportamento da entidade pai.

Por fim temos o **polimorfismo** que remete a possibilidade de algo definir um mesmo comportamento de várias forma. o polimorfismo só é possível graças ao conceito de herança.

## Vantagens do Paradigma Orientado a Objetos

* Reusabilidade: devido a possibilidade da aplicação do conceito de classe que podem ser reutilizadas em projetos diferentes, ou mesmo o conceito de herança dentro de um mesmo projeto.

* Legibilidade e manutenibilidade: como os códigos tem uma representação mais próxima do real devido a capacidade de abstração, é mais fácil entender o comportamento dos objetos, bem como sua implementação a partir das classes. Se o código tem maior legibilidade e por conta até do encapsulamento é possível ter uma melhor manutenibilidade.

* Flexibilidade: a flexibilidade está intimamente ligada a possibilidade de encapsulamento onde retiro a complexidade de algo que será preciso utilizar ou mesmo com a aplicação das classes torno o meu código mais flexível para ampliar o projeto.

* Robustez e confiança: Diante do controle de visibilidade consigo trazer mais segurança e assim robustez e confiabilidade ao código.

# Conceitos de Classes e Objetos
