# Résumé #
Le Rendez-vous représente un rendez-vous accorder au patient suite à une demande. A cet effet, nous aurons, les informations permettant au patient de savoir la date et l’heure de son rendez-vous dans le centre ou avec le médecin.
# Propriétés du Rendez-vous #


|     Name             |  Type           |     Description                       |
|----------------------|-----------------|---------------------------------------|
| **id**               | chaine de caractère |  une chaine de 24 caractères qui identifie de façon unique ce rendez-vous |
| **id_demande**             | chaine de caractère | L’identifiant de la demande  |
| **id_medecin**             | chaine de caractère | L’identifiant du médecin qui va recevoir le patient  |
| **date_rendez-vous**      | chaine de caractère | La date de ce rendez-vous |
| **heure_debut**   | chaine de caractère | L’heure du début du rendez-vous|
| **heure_fin**   | chaine de caractère | L’heure de fin du rendez vous|
| **motifs**   | chaine de caractère | Motifs du rendez-vous|
| **created_at**       |  chaine de caractère  | La date de la création de ce rendez-vous au format [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601). |
| **updated_at**       |  chaine de caractère   |La date de la dernière modification de ce rendez-vous. |
| **deleted_at**       |  chaine de caractère  | La date de la suppression de ce rendez-vous. |

# Création d'un rendez-vous #

Créer un nouveau rendez-vous.

## Requête ##

| METHOD   |     URI                | Paramètres de l'URI     |  Corps de la requête                         | Réponse
|----------|------------------------|---------------------|---------------------------------------|-------------------
| POST     |   ```/v1/rendez-vous```   |   Rien.             |  Au moins, les propriétés **id_demande** et **date_rendez-vous**      | Une représentation du nouveau rendez-vous créer.

## Exemple ##

### Requête ###
```http
POST /v1/rendez-vous HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ 
    "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
    "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
    "date_rendez-vous": "2017-01-20",
    "heure_debut": "09:20"
}
```

### Réponse ###
```json
{
    "status": 201,
    "uri": "/v1/rendez-vouss",
    "rendez-vous": {
        "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
        "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
        "date_rendez-vous": "2017-01-20",
        "heure_debut": "09:20",
        "motifs": "", 
        "created_at": "2017-01-20T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
}
```

# Modifier un rendez-vous #

Modifier les informations d'une rendez-vous spécifique.
## Requête ##

| METHODE   |     URI                    |  Paramètres URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| PUT      |   ```/v1/rendez-vous/:id```   |   *:id* l'id de la rendez-vous à modifier.  |  Les propriétés à modifier.            | Une représentation de la rendez-vous à modifier.

## Exemple ##

### Requête ###
```http
PUT /v1/rendez-vous/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ "motis": “Maux de ventre chronique" }
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/rendez-vous/547c40a7c830c67ac4f49de8",
     "rendez-vous": {
        "id": "547c40a7c830c67ac4f49de8",
        "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
        "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
        "date_rendez-vous": "2017-01-20",
        "heure_debut": "09:20",
        "motifs": "Maux de ventre chronique", 
        "created_at": "2017-01-20T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
    
}
```

# Récupérer la lites de toutes les rendez-vous #
Cette requête retourne un objet contenant un tableau des rendez-vous.
 
## Requête ##

| METHODE   |                    URI                                |  Paramètres de URI                           |  Corps de la Requête                         | Réponse
|----------|-------------------------------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/rendez-vous?page=<page>&perPage=<per_page>```   |   *page* and *perPage* pour paginer     |  Vide.                               | Un tableau paginé des rendez-vous enregistrés dans la base de données.

## Exemple ##

### Requête ###
```http
GET /v1/rendez-vous?page=1&perPage=10 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 2a916aefe13a6614ce554ed8eeb63165c5cf54295c9d4f28dc14daed27991b9ef6bf48b481aa81e7a9333433a469e752263e266f52b5ce6968528e6ca1f21fccb36e2a7cbb5a1e4dbf0d697345f567c3b1ac9f2bd188bf857e29d91f2811e75d6cece28d4b4914f5caaf96b1d3ea65243044fd8077288315745984d8
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/rendez-vous?perPage=10",
    "rendez-vous": {
        "metadata": {
            "page": 1,
            "pages": 1,
            "page_count": 4,
            "total_count": 4,
            "uris": {
                "first": "/v1/rendez-vous?page=1&perPage=10",
                "self": "/v1/rendez-vous",
                "last": "/v1/rendez-vous?page=1&perPage=10"
            },
            "absolute_uris": {
                "first": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/rendez-vous?page=1&perPage=10",
                "self": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/rendez-vous",
                "last": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/rendez-vous?page=1&perPage=10"
            }
        },
        "instances": [
           {
             "id": "547c40a7c830c67ac4f49de8",
             "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
             "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
             "date_rendez-vous": "2017-01-20",
             "heure_debut": "09:20",
             "motifs": "", 
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
             "deleted_by": null
    	},
            {
             "id": "547c40a7c830c67ac4f49de8",
             "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
             "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
             "date_rendez-vous": "2017-01-20",
             "heure_debut": "09:20",
             "motifs": "", 
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
             "deleted_by": null
            },
            {
             "id": "547c40a7c830c67ac4f49de8",
             "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
             "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
             "date_rendez-vous": "2017-01-20",
             "heure_debut": "09:20",
             "motifs": "", 
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
             "deleted_by": null
            },
            {
             "id": "547c40a7c830c67ac4f49de8",
             "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
             "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
             "date_rendez-vous": "2017-01-20",
             "heure_debut": "09:20",
             "motifs": "", 
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
             "deleted_by": null
            }
        ]
    }
}
```

# Récupérer une rendez-vous #

## Requête ##

| METHODE   |                    URI       |  Paramètres  de URI                           |  Corps de la Requête                         | Réponse
|----------|------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/rendez-vous/:id```     |   *id* l'id du rendez-vous a récupérer. |  Vide.                               | Une représentation du rendez-vous demandé.

## Exemple ##

### Requête ###
```http
GET /v1/rendez-vous/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/rendez-vouss/547c40a7c830c67ac4f49de8",
    "rendez-vous": {
             "id": "547c40a7c830c67ac4f49de8",
             "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
             "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
             "date_rendez-vous": "2017-01-20",
             "heure_debut": "09:20",
             "motifs": "", 
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
             "deleted_by": null
     }
}
```

# Supprimer une rendez-vous #

## Requête ##

| METHODE   |     URI                    |  Paramètres de l'URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| DELETE   |   ```/v1/rendez-vous/:id```   |   *:id* l'id de la rendez-vous a supprimer.  |  Vide.                               | Une représentation du rendez-vous supprimé.

## Exemple ##

### Requête ###
```http
DELETE /v1/rendez-vous/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/rendez-vous/547c40a7c830c67ac4f49de8",
    "rendez-vous": {
             "id": "547c40a7c830c67ac4f49de8",
             "id_demande": "d434e58cafe1ac1ec9662f9a6ecc", 
             "id_medecin": "d434e58cafe1ac1ec9662f9a6ecc",
             "date_rendez-vous": "2017-01-20",
             "heure_debut": "09:20",
             "motifs": "", 
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
             "deleted_by": null
     }
}
```

Next [Centres](Centres)