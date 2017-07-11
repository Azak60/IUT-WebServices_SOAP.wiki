## Le projet que nous allons réaliser est un projet Java utilisant des WebServices. Nous créerons un annuaire d'entreprise, avec quelques fonctions d'exemples. Nous apprendrons à mettre tout cela en place, depuis la création du projet jusqu'à l'utilisation de celui-ci.

### Pré-requis : 
* JRE ou JDK Java d'installé sur la machine de développement
* Un IDE (nous utiliserons Eclipse MARS)


### Etape 1 - Création du projet
Dans un premier temps, il est nécessaire de créer un nouveau projet dans Eclipse de type «Dynamic Web Project».
> File -> New -> Dynamic Web Project

De multiples options sont disponibles ici pour modifier votre projet comme bon vous semble.


### Etape 2 - Sélection du serveur
Une fois la création du projet terminée, il est nécessaire de sélectionner le serveur sur lequel le WebService sera déployé. Nous utiliserons dans cet exemple, Apache Tomcat v8.0.


### Etape 3 - Création de la classe de Company.java
Prochaine étape, la création de la classe Company.java. 
C'est la classe contenant la logique métier de chaque "Company" de notre annuaire.
> Effectuer un clic-droit sur le dossier JavaResources/src/[package].beans puis : New -> Class (Java)
On nomme cette classe «Company».

Nous allons maintenant la remplir, de son constructeur, ses attributs et ses méthodes.


### Etape 4 - Création de l'interface CompanyService
L'interface permettra d'indiquer au Service comment utiliser la classe précédemment créee, en déclarant les prototypes des fonctions de la classe Company.
> Effectuer un clic-droit sur le dossier JavaResources/src/[package].service puis : New -> Interface (Java)
On nomme cette interface «CompanyService.java».


### Etape 5 - Création de la classe CompanyServiceImpl
Cette classe possède le code source des corps des fonctions de la classe Company.
Il est nécessaire d'écrire des méthodes qui retournerons des résultats renvoyés par le WebService.


### Etape 6 - Générer le WebService et le client.
> Effectuer un clic-droit sur la classe «Company.java» puis : New ->  Other -> Dossier Web Service -> Web Service
> Cliquez sur suivant.

Comme Web Service Type, sélectionnez : Bottom up Java beans Web Service et l’associer avec la classe «Company.java»
Comme Client, nous allons utiliser un client qui sera généré automatiquement, sélectionner : Java Proxy
La Java Proxy est une classe Java générée comme une application afin d'implémenter la fonctionnalité de client.

Vous pouvez choisir de déployer le WebService sur le serveur tout de suite, en cochant la case déployer.


### Etape 7 - Tester le WebService avec le client
Après la génération, une nouvelle perspective s'ouvre et affiche un Panel contenant les méthodes de notre Service. 
Lors du clic sur une méthode, les «inputs» de cette méthode du service sont affichées. Il suffit de valoriser les inputs, et de cliquer sur le bouton «Envoyer / Invoke». Les valeurs saisies seront envoyé au Web Service par l'intermédiaire du proxy que Eclipse à généré.

Il est également possible de démarrer le proxy, en faisant un clic droit sur le fichier .wsdl -> Web Service -> Test with web service explorer.