# Classificação de Gêneros Textuais Utilizando *Machine Learning*

### Grupo

| Integrantes            | RA       | 
|------------------------|----------|
| Enzo Guarnieri         | 10410074 | 
| Gustavo Vilela Mitraud | 10400866 | 
| Júlia Campolim de Oste | 10408802 | 

### Descrição do problema 

A tarefa de análise e classificação de textos literários é tradicionalmente realizada por profissionais da linguística e literatura, caracterizando-se como um processo subjetivo, manual e de baixa escalabilidade. Esse cenário se torna um problema diante do crescente volume de obras literárias digitalizadas e disponíveis em plataformas online, exigindo métodos mais eficientes para organização e estudo desses materiais.

Nesse contexto, este projeto propõe o desenvolvimento de um sistema de inteligência artificial, baseado em técnicas de ML, com o objetivo de classificar automaticamente textos literários de acordo com o gênero com base na sua descrição. 

O principal desafio na construção do sistema de classificação reside no caráter interpretativo da linguagem literária, uma vez que não são textos padronizados ou previsíveis e frequentemente exploram ambiguidades, metáforas e jogos de linguagem. Tais características exigem do leitor e, por consequência, do sistema, um repertório histórico e cultural mínimo para uma interpretação adequada.

Assim, o desenvolvimento da solução demanda o emprego de técnicas sofisticadas de PLN e ML, capazes de lidar com dados textuais complexos e heterogêneos. 

### Dataset

Para a exploração inicial do tema, foi utilizado um conjunto de dados disponível na plataforma de código aberto Hugging Face. Essa plataforma é amplamente reconhecida pela vasta coleção de datasets prontos para o uso em projetos de ML, além de oferecer uma fácil integração com bibliotecas Python.

Embora o objetivo inicial do projeto fosse trabalhar com dados textuais em português, optou-se por utilizar um conjunto de dados em inglês, devido à maior disponibilidade, variedade e qualidade dos recursos nesse idioma.

O dataset escolhido foi o “goodreads-bookgenres” (SZEMRAJ, 2023), que contém cerca de 7 mil dados. Cada entrada inclui informações como o título do livro, uma breve descrição e os gêneros aos quais a obra está associada. Os gêneros disponíveis são:

* História e política;
* Saúde e medicina;
* Mistério e thriller;
* Artes e design;
* Auto-ajuda e bem-estar;
* Não-ficção;
* Ficção científica e fantasia;
* Esportes e recreação;
* Natureza e meio ambiente;
* Negócios e finanças;
* Romance;
* Filosofia e religião;
* Literatura e ficção;
* Ciência e tecnologia;
* Infantojuvenil;
* Culinária;
* Outros.

Este conjunto oferece um cenário rico e diversificado para o treinamento do modelo que será desenvolvido para classificar as obras literárias com base na sua descrição.

### Resultados

