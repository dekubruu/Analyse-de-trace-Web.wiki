## **Présentation de la trace HTTP 1.1**
***

![image](https://github.com/user-attachments/assets/ddd3d63c-3866-48c2-93ca-9e385817b553)

**1. Description de la trace :**

   * Protocole : `HTTP/1.1`.
   * Participants :
        - Source : `192.168.1.8 (client)`.
        - Destination : `34.107.221.82 (serveur)`.
   * Type d'échange observé :
      - Requêtes `GET `pour deux ressources : `/canonical.html` et `/success.txt?ipv4`.
      - Réponses `HTTP 200 OK` (avec du contenu renvoyé).

**2. Analyse des échanges :**
   
   * Requête `GET `:
      - **Entête** : `HTTP/1.1` .
      - **Rôle du client** : Demander la ressource.
      - **Rôle du serveur** : Répondre à la demande avec un code de statut et le contenu.

   * Réponse `HTTP 200 OK` (Le serveur répond à la requête du client.) :
      - Le corps contient du contenu `HTML` ou `text`.

**3. Analyse de l'en-tête HTTP :**

![image](https://github.com/user-attachments/assets/3d108e70-ceae-4e54-b0fe-dafe780e1ef2)


   * Méthode : `GET`.
   * Version : `HTTP/1.1`.
   * Host : L'adresse du serveur.

***


## **Présentation de la trace HTTP/2**

![image](https://github.com/user-attachments/assets/a5d0dd24-8fc9-4bf2-b5cd-4f91889050f2)

**1. Description de la trace :**

   * Protocole : `HTTP/2`.
   * Participants :
        - Source : `172.16.5.10 (client)`.
        - Destination : `172.16.5.1 (serveur)`.
   * Type d'échange observé :
      - Requête `GET` pour wireshark.png.
      - Réponse 200 OK avec plusieurs trames de type `DATA`.

**2. Analyse des échanges :**
   
   * Requête `GET `(`HTTP/2`) : :
      - Explication : `HTTP/2` utilise un format binaire où les requêtes sont encapsulées dans des frames HEADERS.

   * Réponse `HTTP 200 OK` :
      - La réponse inclut 200 OK, suivie de plusieurs frames `DATA `contenant les données.
   * Frames `DATA `:
      - Explication : Le protocole `HTTP/2` permet une meilleure segmentation et transmission des données par rapport à `HTTP/1.1`.

**3. Analyse de l'en-tête HTTP/2 :**

   * Contrairement à `HTTP/1.1`, `HTTP/2` utilise un format compressé des en-têtes et les divise en frames.
   * Exemples : 
       - HEADERS : Contient la méthode `GET` et le chemin /wireshark.png.
       - DATA : Suite de trames transportant l’image PNG.

**4. Comparaison HTTP/1.1 vs HTTP/2**

| **Critère**               | **HTTP/1.1**                     | **HTTP/2**                        |
|---------------------------|----------------------------------|----------------------------------|
| **Structure**             | Texte en clair (non compressé). | Format binaire compressé (HPACK). |
| **Transmission**          | Une requête/réponse par connexion. | Multiplexage des requêtes/réponses. |
| **Performances**          | Plus lent (latence élevée).     | Plus rapide grâce au multiplexage. |
| **Segmentation**          | Aucun multiplexage des données. | Données segmentées en frames.     |


## **Conclusion**

Pour chaque protocole :

   - `HTTP/1.1` : Plus simple mais limité par les connexions séquentielles.
   - `HTTP/2` : Plus performant grâce à son multiplexage et ses frames compressées.
   
   