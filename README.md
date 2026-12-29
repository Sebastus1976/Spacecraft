SPACECRAFT - DEMO 4 NIVEAUX
Thomson TO8, TO8D, TO9+ et MO6
==============================
Retroworld Gaming - decembre 2026

Spacecraft est un shoot'em up vertical. Le joueur pilote le vaisseau de Stan
en bas de l'ecran et defend la planete Arcadia contre une flotte ennemie :
escadrilles, meteorites, capsules de bonus et un boss a la fin de chaque niveau.
Cette demo contient les 4 premiers niveaux du jeu.


1. LES DISQUETTES
-----------------
Chaque disquette existe en deux formats :
  .fd  pour un emulateur ou un lecteur de disquette
  .sd  pour un SDDRIVE

  spacecraft_demo_4niveaux    Thomson TO8, TO8D et TO9+
  spacecraft_mo6_demo         Thomson MO6


2. MATERIEL
-----------
  TO8, TO8D ou TO9+.
  MO6 (128 Ko).

  Son : carte Amadeus (YM2413 pour la musique, SN76489), pilote v1.5b.
        Sans carte son, le jeu marche, mais sans musique.
  Voix : synthetiseur vocal MEA8000, facultatif.
        Sur TO9+, les voix sont toujours coupees : le modem interne
        occupe les adresses du MEA8000.


3. LANCER LA DEMO
-----------------
  TO8
    Allumer avec la disquette dans le lecteur (ou le fichier .sd choisi
    dans le SDDRIVE), puis lancer la disquette depuis le menu.
    La demo demarre toute seule.

  TO8D et TO9+ avec un SDDRIVE
    Ces machines ont un controleur de disquette interne : il faut d'abord
    le desactiver pour que le SDDRIVE prenne la main.
     1. Choisir le .sd dans le SDDRIVE, allumer, entrer dans le BASIC.
     2. Taper sur une seule ligne, puis ENTREE :

          POKE &HE7E7,&HD4 : POKE &H6081,&HD4 : EXEC &HE007

     3. Lancer ensuite la demo depuis le SDDRIVE, comme sur le TO8.
    A refaire apres chaque allumage.

  TO8D et TO9+ avec le lecteur interne et une vraie disquette
    Rien a desactiver : lancer la disquette depuis le menu, comme sur le TO8.

  MO6
    Mettre la disquette (ou choisir le .sd dans le SDDRIVE), allumer,
    puis choisir "1 BASIC 128". La demo demarre toute seule.

Au premier demarrage, l'ecran reste noir un court instant : le jeu laisse
2 secondes a la carte Amadeus avant de l'initialiser. C'est normal.


4. COMMANDES
------------
  Ecran titre
    bouton de tir, ESPACE ou ENTREE      commencer la partie
    V, ou haut / bas                     voix oui / non (affiche en haut)
    sans rien toucher                    ecran d'information, puis une
                                         partie de demonstration

  Pendant la partie
    manette ou fleches du clavier        deplacer le vaisseau
    bouton de tir, ESPACE ou ENTREE      tirer

  MO6 : les deux prises de manette marchent.


5. LE JEU
---------
  - 4 niveaux, chacun avec 18 escadrilles, des meteorites, puis le boss,
    annonce par une alerte.
  - Combos : points en plus pour les ennemis abattus a la suite, et STRIKE
    (+500) quand une escadrille entiere est detruite.
  - Capsules de bonus : une vie en plus, un canon de plus (jusqu'a 3), tir en
    eventail de 5 pendant 18 secondes.
  - Game over avec le meilleur score.


6. SON ET CHARGEMENTS (pilote Amadeus v1.5b)
--------------------------------------------
  - Le secteur d'amorcage demarre l'horloge du SN et ouvre le relais K1.
  - Avant chaque chargement, le son est coupe et le relais K1 est ouvert :
    pas de bruit numerique pendant la lecture de la disquette.
  - La premiere note apres le chargement referme le relais.
