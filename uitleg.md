# hoe werkt die onoverzichtelijke code nou eigenlijk?

nou, dat is een goede vraag, soms weet ik het ook niet. maar ik weet wel hoe het ongeveer werkt.

(Van de commit: https://github.com/robinbouma7/doolhof-de-game-psp/commit/1d8c0af796279f980f3f0b4bc63016c625c2e673)
!!dit is een oude versie, deze pagina word waarschijnlijk pas weer geüpdatet als het spel af is.

***


laten we beginnen met het hoofd bestand.

main.cpp:

het begint met wat includes, dit is om verschillende dingen te laten werken:

(rij 1 - 5)


***


dan wat code waar ik weet niet precies weet waar het voor is, wel belangrijk denk ik:

(rij 8)


***


dan wat variabelen voor het complete bestand, deze zijn namelijk in meerdere functies nodig dus kunnen ze niet in een functie gemaakt worden:

(rij 10 - 14)


***

dan komt de code om het spel te stoppen. blijf daar maar van af.

(rij 17 - 38)

***

dan komt een functie om de Player te resetten:

(rij 40 - 48)

***

dan komt het death screen,

(rij 50 - 67)

uitleg van dingen:

rij 53: zorgt dat je debug screen text kan gebruiken

rij 54: text om in debug screen te zetten.

rij 56 - 65: kijken voor input en daarna player resetten

***

dan de finish functie, voor info kijk death screen functie.

(rij 68 - 84)


***

dan komt het stuk om de muren te tekenen:

(rij 87 - 103)

uitleg:

rij 88 - 91: array met coördinaten van de muren, voor een nieuwe muur het getal tussen haakjes met 1 omhoog, na alles een komma en dan de coordianten waar je het wil hebben.

rij 95 - 97: alle muren tekenen, als je een nieuwe muur heb moet je bij `j < 9;` per nieuwe muur 1 er bij op.

rij 101: dit tekent de finish


***

dan nu de colision:

(rij 105 - 159)

2 verschillende functies want de finish is hetzelfde maar met andere variabelen en ander resultaat.

deze hoef je niet echt aan te passen, dit werkt gewoon.


***


dan nu de hoofd functie, hier gebeurd erg veel in het programma:

(rij 165+)

rij 167: zorgt dat je het spel kan afsluiten, afblijven dus.

rij 168: zorgt dat de graphics werken.

rij 170 - 206: ongebruikte code, kan je negeren

rij 211 - 327: loop voor beweging en player drawing

rij 217: zorgt voor een zwarte achtergrond en dat sprites verdwijnen nadat je ze beweeg in het spel

rij 220 - 274: beweging, als je goed leest is het vast te begrijpen

rij  277 - 282: tekenen van de player en andere Sprites (die gaan via de functies)
swapbuffers wisselt de buffers nadat er op de buffer die niet op het scherm zichtbaar was de sprites waren getekend. voor exacte vorgolde: zie rij 171 - 176.

daarna alleen ongebruikte code i.v.m. performance


***

makefile:

dit is om het te bouwen, hoef je niet echt aan te passen, als je weet hoe het werkt kan je het wel doen.

***

hiernaast is als bestand nog gfx.cpp, die kan je negeren, die zorgt dat de graphics werken en aanpassingen verkrachten het waarschijnlijk.