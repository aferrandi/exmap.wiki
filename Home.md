Exmap is a spreadsheet application based on [maps](Maps) (key-values), instead of cells.

The purpose is to build [views](Views), which show the data you are interested in in a tabular format (like in a spreadsheet), and dynamically change when the data they are based on change.

A view is built upon [maps](Maps), not single cells. Maps are columns of data, but each cell of the map has a key. For example a map describing the prices of cars, have one price-value for each car model, and as key the car model name.

Keys are the way to show **related values of different maps in the same rows in a view**. For example a map describing the prices of cars and a map describing the max speeds of cars will have both as key the car model. When put in a view, they will show the price and max speed for an "Alfa Romeo Giulietta" in the same row of the view, labeled as "Alfa Romeo Giulietta".  

Maps can:
* be stored as data in the disk (and therefore it is possible to [create them or edit them](UI%3A-Map.Editor))
* come from a database or external source (and therefore their values can change dynamically)
* be the result of a [calculation](Calculations), which is a function applied to other maps.

# Concepts 

[Exmap structure: maps, calculations, views](Structure)  
[The whole system architecture](Architecture)  
[The server architecture](Server-Architecture)  
[Maps, the data](Maps)  
[Calculations, calculate maps from other maps](Calculations)  
[Functions, the calculations building blocks](Functions)  
[Views, to display maps](Views)  
[Projects, containing maps, calculations and views](Projects)  

# User interface

[The web client ](UI%3A-Projects)  
[Display views](UI%3A-Views)  
[Create or edit maps](UI%3A-Map.Editor)  
[Create or edit calculations](UI%3A-Calculation-Editor)  
[Create or edit views](UI%3A-View-Editor)  

# Install

[Install and try the docker image](Install)

# Development

[Develop new functions](DevelopmentUI:%3A-how-to-add-functions)  
