# TP2 – Mise en œuvre de Jakarta XML Web Services (SOAP)
Amal Ben Fraj 
LSI3 1TP1
## 1. Présentation du TP

Ce TP a pour objectif de mettre en œuvre un service Web SOAP en Java à l'aide de JAX-WS.

Nous avons développé un service Web de calculatrice permettant d'effectuer quatre opérations mathématiques : addition, soustraction, multiplication et division.

Le service est publié sur un serveur local et testé à l'aide de SOAPUI.

## 2. Environnement de travail

- **Langage :** Java
- **IDE :** Eclipse
- **Gestion de projet :** Maven
- **Technologie :** JAX-WS / SOAP
- **Outil de test :** SOAPUI
- **Adresse du service :** http://localhost:8080/CalculatriceWS
- **Adresse WSDL :** http://localhost:8080/CalculatriceWS?wsdl

## 3. Structure du projet

Le projet est organisé comme suit :

```text
CalculatriceWS/
│
├── src/main/java/
│   ├── service/
│   │   ├── ICalculatrice.java
│   │   └── Calculatrice.java
│   │
│   └── serveur/
│       └── ServeurJWS.java
│
├── captures/
│   ├── projet_eclipse.png
│   ├── pom_xml.png
│   ├── interface.png
│   ├── calculatrice.png
│   ├── serveur.png
│   ├── console.png
│   ├── wsdl.png
│   ├── somme.png
│   ├── soustraction.png
│   ├── multiplication.png
│   └── division.png
│
├── pom.xml
└── README.md
```

## 4. Description des classes

### ICalculatrice.java

Cette interface définit les quatre opérations Web à exposer :

- somme(a, b)
- soustraction(a, b)
- multiplication(a, b)
- division(a, b)

Elle utilise les annotations `@WebService`, `@WebMethod` et `@WebParam`.

### Calculatrice.java

Cette classe implémente l'interface ICalculatrice et contient les méthodes permettant d'effectuer les calculs mathématiques.

Une vérification est effectuée pour empêcher la division par zéro.

### ServeurJWS.java

Cette classe permet de publier le service Web SOAP à l'aide de la méthode `Endpoint.publish()`.

Le service est accessible à l'adresse :

http://localhost:8080/CalculatriceWS

## 5. Déploiement du service Web

Après l'exécution de la classe `ServeurJWS`, le serveur SOAP démarre et affiche l'adresse du service.

Le fichier WSDL est accessible à l'adresse suivante :

http://localhost:8080/CalculatriceWS?wsdl

Le WSDL décrit les opérations disponibles, leurs paramètres et les informations nécessaires à la communication avec le service.

## 6. Tests avec SOAPUI

Les tests ont été réalisés avec SOAPUI en utilisant les requêtes SOAP générées à partir du fichier WSDL.

### Plan de tests

| Opération | Valeurs | Résultat attendu |
|---|---|---|
| Somme | 10 et 5 | 15 |
| Soustraction | 20 et 8 | 12 |
| Multiplication | 6 et 7 | 42 |
| Division | 20 et 4 | 5 |
| Division par zéro | 10 et 0 | SOAP Fault |

Les quatre premières opérations retournent les résultats attendus.

Le test de division par zéro provoque une erreur SOAP (SOAP Fault), car cette opération est interdite.

## 7. Captures d'écran
7.1. Démarrage et publication du service

Capture 6 – Démarrage du serveur SOAP
![Résultat de l'exécution](captures/console.png)

Capture 7 – Fichier WSDL
Affichage du fichier WSDL dans le navigateur, présentant les opérations disponibles du service Web.

7.2. Tests du service avec SOAPUI
Capture 8 – Test de l'opération somme
![Résultat de l'exécution](captures/somme.png)

Capture 9 – Test de l'opération soustraction
![Résultat de l'exécution](captures/soustraction.png)

Capture 10 – Test de l'opération multiplication
![Résultat de l'exécution](captures/multiplication.png)

Capture 11 – Test de l'opération division
![Résultat de l'exécution](captures/division.png)

Capture 12 – Test de division par zéro
![Résultat de l'exécution](captures/division-zéro.png)
Vérification de la gestion de l'erreur lors d'une division par zéro. Le service retourne une erreur SOAP Fault.


## 8. Conclusion

Ce TP nous a permis de comprendre le fonctionnement des services Web SOAP et de mettre en pratique la technologie JAX-WS avec Java.

Nous avons appris à créer une interface de service Web, à implémenter ses opérations, à publier le service et à tester les différentes méthodes à l'aide de SOAPUI.
