# Compte rendu de TP
## Observer HTTP : du navigateur à Wireshark

**Module :** Architectures et applications web  
**Thème :** Analyse des échanges HTTP dans le navigateur et avec Wireshark  
**Environnement :** Windows, serveur local Apache/PHP, navigateur web, Wireshark  
**Étudiant(e) :** DJE ABOT ANGE MICHEL 
**Date de réalisation :** 06/12/2026  
**Enseignant(e) :** Dr N'GORAN RODRIGUE

---

## 1. Introduction

Dans ce TP, nous avons étudié le fonctionnement des échanges HTTP entre un navigateur et un serveur web. Nous avons observé les requêtes et les réponses HTTP à l'aide des outils de développement du navigateur et de Wireshark.

Les manipulations ont été réalisées sur un serveur local à l'aide de l'adresse `http://localhost`, afin d'observer les échanges HTTP sans chiffrement.

## 2. Objectifs du TP

Les objectifs de ce travail pratique étaient de :

- identifier les principales informations d'une requête et d'une réponse HTTP ;
- observer plusieurs codes de réponse HTTP ;
- comprendre le rôle des redirections et du cache ;
- découvrir les échanges entre un navigateur et un serveur web.

## 3. Environnement et outils utilisés

| Élément | Description |
| --- | --- |
| Système d'exploitation | Windows |
| Serveur web | Apache |
| Langage côté serveur | PHP |
| Outil d'analyse réseau | Wireshark |
| Adresse de test | `http://localhost/Tp_architectureWeb/formulaire.php` |



## 4. Déroulement et résultats des manipulations

### 4.1. Observation d'une requête HTTP simple

Nous avons ouvert la page `formulaire.php` depuis le serveur local, puis consulté les informations de la requête dans l'onglet **Réseau** du navigateur.

#### Résultats relevés

| Élément | Valeur observée |
| --- | --- |
| Méthode | `GET` |
| URL complète | `http://localhost/Tp_architectureWeb/formulaire.php` |
| Code de statut | `200 OK` |
| Version HTTP | `HTTP/1.1` |
| `Host` | `localhost` |
| `User-Agent` | `Mozilla/5.0 (Windows NT 10.0; Win64; x64)` |
| `Content-Type` (réponse) | `text/html; charset=UTF-8` |
| `Content-Length` | `402` |
| `Server` | `Apache/2.4.65 (Win64), OpenSSL/3.5.1, PHP/8.5.12` |
| Durée relevée | `4 ms` et `3 ms` |

Le code `200 OK` indique que la requête a été traitée avec succès et que le serveur a renvoyé une réponse.

#### Captures d'écran

![Observation de la requête dans Wireshark](captures/Capture%20etape1.png)

![Observation dans le navigateur](captures/Capture%20etape1_1.png)

### 4.2. Observation d'une erreur 404

Nous avons demandé une ressource inexistante sur le serveur local. Le navigateur a affiché le code suivant :

**Code de statut :** `404 Not Found`

**Message affiché :**

```text
Not Found
The requested URL was not found on this server.

Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12
Server at localhost Port 80
```

Le code `404` signifie que le serveur n'a pas trouvé la ressource correspondant au chemin demandé.

### 4.3. Observation d'une redirection HTTP

Lors de l'accès à `redirige.php`, le serveur a renvoyé une réponse de redirection.

| Élément | Valeur observée |
| --- | --- |
| Code de statut | `302 Found` |
| En-tête `Location` | `formulaire.php` |
| Résultat | Le navigateur a été redirigé vers `formulaire.php` |

Le serveur indique au navigateur, grâce à l'en-tête `Location`, qu'il doit demander une autre ressource. Le navigateur effectue alors une nouvelle requête vers `formulaire.php`.

![Capture de la redirection dans Wireshark](captures/capture%20etape5.png)

### 4.4. Observation du cache HTTP

Lors du rechargement de la ressource, le navigateur a reçu le code :

**`304 Not Modified`**

Les en-têtes conditionnels relevés étaient :

```http
If-Modified-Since: Wed, 25 Nov 2026 19:14:50 GMT
If-None-Match: "11d-6611ea41dc648"
```

Le code `304` indique que la ressource n'a pas été modifiée depuis la version détenue par le navigateur. Le navigateur peut donc réutiliser sa copie en cache au lieu de télécharger à nouveau le contenu.

![Capture de l'observation du cache](captures/capture%20etape6.png)

### 4.5. Observation d'un site réel

Le site choisi pour cette manipulation était celui de l'association des étudiants de l'ESATIC, **REPAE**.

![Capture de l'observation du cache](captures/capture%20REPAE.png)


#### Résultats relevés

| Indicateur | Valeur observée |
| --- | --- |
| Données transférées | `2 155 ko / 2 155 ko` |
| Ressources chargées | `5 358 ko / 5 419 ko` |
| Requêtes | `201 / 235` |
| Temps de chargement complet | `3,2 min` |
| Versions HTTP rencontrées | `h2` et `h3` |

Ces résultats montrent qu'une page web réelle peut nécessiter un nombre important de requêtes et de ressources. Les protocoles HTTP/2 (`h2`) et HTTP/3 (`h3`) ont également été observés.

schematisé la prise de main TCP

       CLIENT                                      SERVEUR
         |                                            |
         |                                            |
         |  1. SYN                                    |
         | ---------------------------------------->  |
         |  Demande d'établissement de connexion      |
         |                                            |
         |  2. SYN-ACK                                |
         | <----------------------------------------  |
         |  Acceptation et confirmation               |
         |                                            |
         |  3. ACK                                    |
         | ---------------------------------------->  |
         |  Confirmation finale                       |
         |                                            |
         |                                            |
         |       CONNEXION TCP ÉTABLIE                |
         |                                            |
         | <========= Échange de données =========>   |
         |                                            |

## 5. Réponses aux questions du TP

### 5.1. Pourquoi dit-on que HTTP est sans état ? Qu'est-ce qui permet malgré tout au serveur de reconnaître un visiteur ?

HTTP est un protocole dit **sans état** (*stateless*), car chaque requête est indépendante des précédentes. Par défaut, le serveur ne conserve pas automatiquement le contexte des requêtes précédentes d'un client.

Pour maintenir cette reconnaissance, on utilise notamment les **cookies** et les **sessions** :

- **Cookie :** petite donnée enregistrée dans le navigateur et renvoyée au serveur lors des requêtes suivantes.
- **Session :** mécanisme permettant au serveur de conserver des informations relatives à un utilisateur. Elle est généralement associée à un identifiant de session stocké dans un cookie.

### 5.2. Où se trouvent les données d'un formulaire envoyé en GET et en POST ? L'une des deux méthodes est-elle sûre sans HTTPS ?

Avec la méthode **GET**, les données sont placées dans l'URL, sous forme de paramètres après le caractère `?`.

Exemple :

```http
GET /recherche?nom=Ange&ville=Abidjan HTTP/1.1
```

Avec la méthode **POST**, les données sont placées dans le corps (*body*) de la requête HTTP.

Exemple :

```http
POST /connexion HTTP/1.1
Content-Type: application/x-www-form-urlencoded

nom=Ange&motdepasse=exemple
```

Aucune des deux méthodes n'est sûre pour transmettre des informations confidentielles sans HTTPS. Sans chiffrement, les données peuvent être interceptées et lues sur le réseau, qu'elles soient dans l'URL (GET) ou dans le corps de la requête (POST).

### 5.3. Que contient la réponse à une requête HEAD ?

La méthode HTTP `HEAD` permet de demander les informations d'une ressource sans télécharger son contenu.

La réponse contient les en-têtes HTTP qu'une réponse GET correspondante fournirait, mais sans le corps (*body*) de la réponse. On peut notamment retrouver le code de statut, le type du contenu et les informations de mise en cache.

### 5.4. Combien de paquets faut-il pour ouvrir une connexion TCP ? À quoi sert chacun ?

L'établissement normal d'une connexion TCP nécessite **trois segments** :

1. **SYN (*Synchronize*) :** le client demande l'établissement d'une connexion TCP.
2. **SYN-ACK (*Synchronize-Acknowledge*) :** le serveur répond pour accepter la demande et confirmer la réception du SYN du client.
3. **ACK (*Acknowledge*) :** le client confirme la réception de la réponse du serveur.

La connexion TCP est alors établie et les deux machines peuvent échanger des données.

### 5.5. Quelles informations Wireshark montre-t-il pour un site en HTTPS, et lesquelles cache-t-il ?

Lorsqu'on visite un site utilisant HTTPS, les données HTTP sont chiffrées grâce à TLS.

Wireshark permet notamment de voir les adresses IP source et destination, les ports utilisés, le volume des données échangées et certaines informations de négociation TLS. Le nom de domaine peut aussi être visible dans certains cas.

En revanche, le contenu des pages HTML, les mots de passe, les données des formulaires, les cookies HTTP et le contenu des réponses sont normalement protégés par le chiffrement TLS.

## 6. Conclusion générale

Ce TP nous a permis d'observer plusieurs échanges HTTP entre un navigateur et un serveur web. Nous avons notamment relevé une requête GET avec une réponse `200 OK`, une erreur `404 Not Found`, une redirection `302 Found` et une réponse `304 Not Modified` liée au cache.

L'observation d'un site réel a également montré qu'une page web peut charger de nombreuses ressources et utiliser différentes versions du protocole HTTP, notamment HTTP/2 et HTTP/3.

Les questions du TP nous ont permis de revoir le fonctionnement des méthodes GET, POST et HEAD, le caractère sans état de HTTP, l'établissement d'une connexion TCP et le rôle du chiffrement HTTPS.
