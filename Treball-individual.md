**# # # # # # Introducció**
En aquesta pràctica hem implementat el que vam fer amb vue i html però aquest cop amb phaser, el joc del memory passat a phaser i un nou mode de joc en el qual es van superant nivells fins que ja no es pot més.

**# Descripció del disseny del joc**
En el disseny del joc el mode 1 o Phaser Game es igual al de vue amb similituds molt gran, el mode 2 de joc o Phaser Game Rush Mode és un mode de joc en el qual se superen nivells, a les opcions es pot escollir el nivell inicial el qual pot arribar fins al 15, a partir d'aquí el jugador ha d'avançar ell mateix.
En el mode de joc la puntuació és el nivell al qual s'arriba, el número de vides són els 100 punts que es tenen a l'inici i cada error en descompta 20, cada ronda parell divideix el temps de mostra de cartes per 1.5 i cada ronda senar suma una carta fins a un màxim de 6, un cop assolit aquest màxim cada ronda dividirà el temps pel mateix nombre de 1.5.
Les partides guardades en aquest mode es guarden en un array diferent del de les partides normals, també s'accedeixen des d'una pàgina diferent.

**# Descripció de les parts més rellevants de la implementació**
Una de les parts més rellevants ha sigut la implementació de l'array de cartes trobades, el qual té el nom d'una de les cartes de la parella quan es descobreix, el qual utilitzem més endavant com a mesura si la partida és guardada i s'ha de carregar. En crear les parts 'back' de les cartes comprovem l'array i si ja s'ha descobert la carta no es crea el 'back'.
Guardar la informació de la ronda per al mode 2 en la qual la informació un cop acabada la ronda es modifica per a tenir les característiques de la següent ronda i llavors es guarden en el session storage.
Igual en perdre la partida però primer es comprova si és té el bool passat com a true i llavors es guarda la partida per a mostrar-la al ranking.

**# Conclusions i problemes trobats**
En conclusió phaser facilita la programació del joc en comparació a utilitzar només funcions de js i html.
Els problemes més grans que he trobat han sigut per guardar les partides i mostrar-les correctament, la resta no ha comportat un gran problema en general.