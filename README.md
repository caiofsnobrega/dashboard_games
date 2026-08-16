# Power BI | Dashboard Vendas de Jogos Eletrônicos  

*[Click here for the English version](README-en.md)*

### Dashboard no Power BI com indicadores de faturamento, filtros e gráficos interativos apresentando dados de vendas de jogos eletrônicos.

![Dashboard e Filtros](images/games-filtros.gif)


### Objetivo do Projeto: 
Este dashboard cumpriu o objetivo de apresentar com clareza o panorama do histórico de vendas de jogos eletrônicos em âmbito mundial entre 1982 e 2015. A base abrange jogos com vendas acima de 100.000 cópias. Se destacam jogos clássicos como SuperMario e Tetris, além de renomadas plataformas e publishers, como Sony e Ubisoft.  

O dataset contém dados de faturamento por regiões do mundo, além da soma global, e apresenta ainda a classificação do gênero e ano de lançamento de cada game.  

Com base nessas informações foi possível elaborar o dashboard com opções de filtros para:
- data de lançamento / período de tempo;
- publisher e plataformas;
- recorte geográfico.

É possível selecionar um período de tempo específico que altera todo o dashboard de acordo com a filtragem. Conforme se observa abaixo, ao selecionarmos um período específico, os gráficos se ajustam para apresentar os dados filtrados, revelando qual o jogo mais vendido e os Publishers que mais faturaram na época, por exemplo.

![Filtro de tempo](images/games-time-frame.gif)


Informações rápidas das "dicas de ferramentas", recurso que permite visualizar facilmente detalhes específicos de um componente de algum gráfico ao passar a seta do mouse:  


![KPIs](images/tool-tips.gif)

### Principais Desafios: 
Tratei a base no Power Query e gerei uma nova tabela por meio da transposição apenas das colunas das regiões (União Europeia, Japão, EUA e Outros). Somente dessa forma foi possível viabilizar a opção desse tipo de filtro, uma vez que as regiões são nomes de colunas na tabela original. 

![Tabela Original](images/tela_tabela_principal_games.png)

Nova coluna criada contendo as 4 regiões cruzando com os demais dados:

![Nova Tabela](images/tela_tabela_regioes_games.png)



Tecnologias Utilizadas: Power BI, Power Query  
Dataset: Video Game Sales (Kaggle)  
Link: https://www.kaggle.com/datasets/gregorut/videogamesales/data
