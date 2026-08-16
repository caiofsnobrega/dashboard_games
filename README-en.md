# Power BI | Video Game Sales Dashboard

### A Power BI dashboard featuring revenue metrics, filters, and interactive charts displaying video game sales data.

![Dashboard and Filters](images/games-filtros.gif)


### Project Objective:
This dashboard successfully presents a clear overview of global video game sales history from 1982 to 2015. The dataset covers games with sales exceeding 100,000 copies. It highlights classic titles like *Super Mario* and *Tetris*, as well as renowned platforms and publishers such as Sony and Ubisoft.

The dataset includes revenue figures by global region—along with a global total—and categorizes each game by genre and release year.

Based on this information, the dashboard was designed with filtering options for:
- release date / time period;
- publisher and platforms;
- geographic region.

Users can select a specific time period, which dynamically updates the entire dashboard based on the filter. As shown below, selecting a specific period adjusts the charts to display the filtered data, revealing—for instance—the best-selling game and the highest-grossing publishers for that era.

![Time Filter](images/games-time-frame.gif)


Quick insights via "tooltips"—a feature that allows users to easily view specific details about a chart component by hovering the mouse cursor over it:


![KPIs](images/tool-tips.gif)

### Key Challenges:
I processed the dataset in Power Query and generated a new table by transposing only the region columns (European Union, Japan, USA, and Others). This step was essential to enable this type of filtering, as the regions appeared as column headers in the original table.  

![Original Table](images/tela_tabela_principal_games.png)

New column created containing the 4 regions, cross-referenced with the other data:

![New Table](images/tela_tabela_regioes_games.png)

Technologies Used: Power BI, Power Query  
Dataset: Video Game Sales (Kaggle)  
Link: https://www.kaggle.com/datasets/gregorut/videogamesales/data
