# TP-12 Service SOAP avec Apache CXF

Ce projet met en œuvre un service Web SOAP simple en utilisant **Apache CXF**, **Jakarta JAX-WS**, et **Jakarta JAXB**. Il démontre comment exposer un service web, générer le WSDL, et sécuriser le service à l'aide de **WS-Security** (UsernameToken).

## Description

Le projet expose un service `HelloService` avec deux opérations :
1. `SayHello`: Prend un nom en entrée et retourne un message de salutation.
2. `FindPerson`: Prend un ID en entrée et retourne un objet `Person`.

Il inclut deux serveurs :
*   **Server** : Un serveur SOAP standard sans sécurité.
*   **SecureServer** : Un serveur SOAP sécurisé nécessitant une authentification par nom d'utilisateur et mot de passe (WS-Security).

## Prérequis

*   **Java 17** ou version supérieure
*   **Maven** 3.8+

## Structure du Projet

*   `com.acme.cxf.api` : Interfaces du service Web (annotateés avec JAX-WS).
*   `com.acme.cxf.impl` : Implémentation du service.
*   `com.acme.cxf.model` : Modèles de données (POJO annotés avec JAXB).
*   `com.acme.cxf.security` : Gestion des callbacks de sécurité (mots de passe).
*   `com.acme.cxf.Server` : Classe principale pour lancer le serveur non sécurisé.
*   `com.acme.cxf.SecureServer` : Classe principale pour lancer le serveur sécurisé.

## Installation et Compilation

Pour compiler le projet et télécharger les dépendances, exécutez la commande suivante à la racine du projet :

```bash
mvn clean package
```

## Exécution

### 1. Serveur Standard (Non sécurisé)

Pour lancer le serveur standard :

**Via Maven :**
```bash
mvn exec:java -Dexec.mainClass="com.acme.cxf.Server"
```

**Ou via votre IDE** en exécutant la méthode `main` de la classe `com.acme.cxf.Server`.

Une fois lancé, le WSDL est accessible à l'adresse :
*   URL : `http://localhost:8080/services/hello`
*   WSDL : [http://localhost:8080/services/hello?wsdl](http://localhost:8080/services/hello?wsdl)

### 2. Serveur Sécurisé (WS-Security)

Pour lancer le serveur sécurisé :

**Via Maven :**
```bash
mvn exec:java -Dexec.mainClass="com.acme.cxf.SecureServer"
```

**Ou via votre IDE** en exécutant la méthode `main` de la classe `com.acme.cxf.SecureServer`.

Le serveur sécurisé utilise l'intercepteur `WSS4JInInterceptor` pour valider les tokens `UsernameToken`.

*   URL : `http://localhost:8080/services/hello-secure`
*   WSDL : [http://localhost:8080/services/hello-secure?wsdl](http://localhost:8080/services/hello-secure?wsdl)

**Identifiants de test configurés :**
*   **Utilisateur** : `student`
*   **Mot de passe** : `secret123`

## Dépendances Principales

*   `cxf-rt-frontend-jaxws` : API Frontend JAX-WS pour CXF.
*   `cxf-rt-transports-http-jetty` : Transport HTTP utilisant Jetty (serveur embarqué).
*   `cxf-rt-ws-security` : Support pour WS-Security.
*   `jakarta.xml.bind-api` & `jaxb-runtime` : Liaison XML (nécessaire pour Java 11+).

## Notes

Ce projet est configuré pour utiliser **Java 21** (dans les propriétés) et une compatibilité de compilation **Java 17**. Assurez-vous d'utiliser un JDK compatible.
