Le projet PageTypeToPrint utilise le langage PHP pour transformer le texte saisi au format markdown en HTML, afin de pouvoir l'afficher dans un navigateur web, et en générer un PDF imprimable, via Paged.js et les fonctionnalités internes des navigateurs (Chrome ou Chromium, pour le moment).

Sur un ordinateur "domestique", on peut installer un "logiciel" qui intègre les différents fonctionnalités d'un serveur web. On parle alors de serveur local ou de serveur de développement.

Les outils les plus simples à utiliser sont : [MAMP](https://www.mamp.info/en/downloads/), [WAMP](https://www.wampserver.com/) et [Xampp](https://www.apachefriends.org/fr/index.html).

## AMP ?

L'accronyme AMP signifie Apache + MySQL + PHP.
- Apache est un _serveur web_ : le serveur HTTP répond aux requêtes et transmet les pages Web.
- MySQL (ou Maria DB) et un _Serveur de base de données_ : il gère les éventuelles bases de données (inutiles dans le cas de PageTypeToPrint)
- PHP est un langage de script : il va permettre d'effectuer des opérations sur le seveur et fabriquer des pages HTML.

## M / W / X + AMP

- [M(AMP)](https://www.mamp.info/en/downloads/) est utilisable sur Mac (originellement) et sur Windows
- [W(AMP)](https://www.wampserver.com/) Server est dédié à Windows
- [X(AMP)p](https://www.apachefriends.org/fr/index.html) est multiplateforme (à utiliser si les deux autres ne fonctionnent pas sur votre ordinateur) 

## MAMP

[MAMP](https://www.mamp.info/en/downloads/) est l'outil le plus simple. Il s'installe comme une application habituelle (double-clicker puis suivre les étapes), avec comme spécificité sur Windows de préférer être installé à la racine du disque dur, dans un dossier `C:\\MAMP`.

L'installation génère un sous-dossier nommé `htdocs` qui est destiné à stocker vos sites web locaux.