K.Généalogie --- Extension Tag GEDCOM 


Tag GEDCOM : _K01
Nom : Progression de la recherche
Type de valeur : entier (INTEGER)
Plage autorisée : 0 à 100
Unité : pourcentage

Description :

_K01 est une extension GEDCOM créée par K.Généalogie pour enregistrer l'état d'avancement d'une recherche en généalogique.
La valeur représente le pourcentage d'avancement de la recherche .
Les valeurs doivent être comprises entre 0 et 100.

Déclaration dans HEAD.SCHMA :

L'extension peut être déclarée dans l'en-tête GEDCOM avec :

0 HEAD
1 SCHMA
2 TAG _K01 https://github.com/Vroman-Cedric/KGenealogie/GEDCOM

Cette déclaration permet d'identifier la définition de l'extension _K01.

Règles :

_KPROG utilise une valeur entière.

La valeur minimale est 0.
La valeur maximale est 100.
La valeur ne doit pas être écrite avec le symbole %.
75 signifie donc 75 %, et non 75 % écrit sous la forme 75%.
_K01 est une extension de K.Généalogie et n'est pas un tag standard GEDCOM.

Compatibilité :

Les logiciels qui ne connaissent pas _KP01 peuvent ignorer cette extension sans empêcher la lecture des autres données GEDCOM.
K.Généalogie utilise _K01 pour conserver l'information de progression des recherches lors de l'export et de l'import GEDCOM.

K.Généalogie --- Cédric Vroman

Projet : https://github.com/Vroman-Cedric/KGenealogie
