
etape 1

| Élément à relever | Où le trouver | Valeur observée |
| --- | --- | --- |
| Méthode | En-têtes, ligne de requête | GET |
| URL complète | En-têtes | http;//localhost/Tp_architectureWeb/formulaire.php |
| Code de statut | En-têtes, ligne de statut | 200 OK |
| Version de HTTP | En-têtes | HTTP v1.1 |
| `Host` | En-têtes de requête | localhost |
| `User-Agent` | En-têtes de requête | Mozilla /5.0 (windows NT 10.0; Win64; x64) |
| `Content-Type` | En-têtes de réponse | text/html; encodage UTF-8 |
| `Content-Length` | En-têtes de réponse | 402  |
| `Server` | En-têtes de réponse | Apache/2.4.65(win64),OpenSSL/3.5.1, PHP/8.5.12 |
| Durée totale | Onglet Délais (*Timings*) | 4ms 3ms |

etape 3:entete content type tex/html carset=UTF-8

etape 4: le code de statut est 404 et le message est " Not Found
The requested URL was not found on this server.

Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12 Server at localhost Port 80 "

etape 5:  code 302 Found 
        location formulaire.php
    le navigateur nous a redirigé vers un fichier qui existe qui est formulaire 

etape 6
code 304 Not modifed (a partir du cache de disque)
if-Modified-Since: web,25 Nov 2026 19:14:50 GMT
if-None-Match: "11d-6611ea41dc648"


etape 7
site choisi , association des etudiants esatic, REPAE
2 155 ko / 2 155 ko transférés
5 358 ko / 5 419 ko ressources chargées
201/235 demandes( requetes)
temps de chargement complet 3.2 min 
version de HTTP rencontré h2 et h3




| Symptôme | Où regarder en premier | Ce qu'on cherche |
| --- | --- | --- |
| Le formulaire n'envoie rien | Navigateur, onglet Réseau | La requête est-elle partie ? Avec quelle méthode et quels champs ? |
| `$_POST` ou `$_GET` est vide en PHP | Navigateur, Paramètres et en-têtes | Le nom du champ (`name`), la méthode, le `Content-Type` |
| Page blanche ou erreur 500 | Journal d'erreurs PHP, puis navigateur | Le message d'erreur, la taille de la réponse |
| Erreur 404 | Navigateur | Le chemin exact demandé |
| « Trop de redirections » | Navigateur, Conserver les journaux | La chaîne de 301/302 et leurs `Location` |
| Mes modifications CSS n'apparaissent pas | Navigateur | Ressource servie depuis le cache (304) |
| Site lent | Navigateur, colonne Durée et Délais | La ressource la plus lente ou la plus lourde |
| Le site ne répond pas du tout | Wireshark, filtres `dns` puis `tcp` | Réponse DNS ? `[SYN]` sans réponse ou `[RST]` ? |
| Une application mobile ou un autre serveur n'arrive pas à joindre l'API | Wireshark | La requête envoyée et la réponse reçue |
| Le JavaScript n'arrive pas à lire la réponse JSON | Navigateur (Réponse) ou Wireshark (flux TCP) | Du texte parasite (erreur PHP, espace) dans la réponse |


## Mémo des filtres Wireshark

| Filtre d'affichage | Ce qu'il garde |
| --- | --- |
| `http` | Les messages HTTP en clair |
| `http.request` | Les requêtes seulement |
| `http.response.code == 404` | Les réponses 404 |
| `http.request.method == "POST"` | Les envois de formulaire en POST |
| `tcp.port == 80` | Tout le trafic TCP sur le port 80, poignée de main comprise |
| `tcp.flags.syn == 1` | Les ouvertures de connexion |
| `dns` | Les requêtes et réponses DNS |
| `tls` | Les échanges HTTPS (chiffrés) |
| `ip.addr == 192.168.1.10` | Ce qui part de cette adresse ou y arrive |