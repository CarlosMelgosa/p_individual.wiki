Per començar la practica un cop creada la carpeta pi_3:
El primer que he modificat ha set en el game_controler he creat el objecte json per a recuperar les dades de la localstorage i seguidament el gamedata per a crear un objecte de javascript.
Llavors des de created modifico this.num_cards per a que agafi el numero de cartes del local storage.
El mateix amb la dificultat, però, creant al vue una variable dificultat per a poder cridarla desde la resta de punts per a modificar la quantitat.
Llavors he creat una sèrie de if-else que modifiquen la variable que he creat per al temps i que es la que activa el settimeout que gira totes les cartes després de un temps.
per últim he modificat el for que afegia cartes girades al array per a que les afegeixi mostrant-les i que llavors el setimeout les doni la volta per a que es mostri la part del darrera.
