# Résumé #
La Demande représente une demande de rendez-vous émis par un patient qui sera ensuite confirmer par une requête de rendez.
# Propriétés de la Demande #


|     Name             |  Type           |     Description                       |
|----------------------|-----------------|---------------------------------------|
| **id**               | chaine de caractère |  une chaine de 24 caractères qui identifie de façon unique ce demande |
| **id_patient**             | chaine de caractère | Le nom de ce demande  |
| **date_demande**      | chaine de caractère | Le prénom de ce demande |
| **etat**   | chaine de caractère | L'URL de l'image du demande|
| **created_at**       |  chaine de caractère  | La date de la création de ce demande au format [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601). |
| **updated_at**       |  chaine de caractère   |La date de la dernière modification de ce demande. |
| **deleted_at**       |  chaine de caractère  | La date de la suppression de ce demande. |

# Création d'une demande #

Créer une nouvelle demande.

## Requête ##

| METHOD   |     URI                | Parametres de l'URI     |  Corps de la requête                         | Réponse
|----------|------------------------|---------------------|---------------------------------------|-------------------
| POST     |   ```/v1/demandes```   |   Rien.             |  Au moins, les propriétés **id_patient** et **date_demande**      | Une représentation du nouveau demande créer.

## Exemple ##

### Requête ###
```http
POST /v1/demandes HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ 
    "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
    "date_demande": "2017-01-20"
}
```

### Réponse ###
```json
{
    "status": 201,
    "uri": "/v1/demandes",
    "demande": {
        "id": "547c40a7c830c67ac4f49de8",
        "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
        "date_demande": "2017-01-20"
        "etat": "en_cours",
        "created_at": "2017-01-20T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
}
```

# Modifier un demande #

Modifier les informations d'une demande spécifique.
## Requête ##

| METHODE   |     URI                    |  Paramètres URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| PUT      |   ```/v1/demandes/:id```   |   *:id* l'id de la demande à modifier.  |  Les propriétés à modifier.            | Une représentation de la demande à modifier.

## Exemple ##

### Requête ###
```http
PUT /v1/demandes/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ "image_file_url": "http://ec2-54-148-206-6.us-west-2.compute.amazonaws.com/files/trafficlights.png" }
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/demandes/547c40a7c830c67ac4f49de8",
     "demande": {
        "id": "547c40a7c830c67ac4f49de8",
        "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
        "date_demande": "2017-01-20"
        "etat": "en_cours",
        "created_at": "2017-01-20T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
    
}
```

# Récupérer la lites de toutes les demandes #
Cette requête retourne un objet contenant un tableau des demandes.
 
## Requête ##

| METHODE   |                    URI                                |  Paramètres de URI                           |  Corps de la Requête                         | Réponse
|----------|-------------------------------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/demandes?page=<page>&perPage=<per_page>```   |   *page* and *perPage* pour paginer     |  Vide.                               | Un tableau paginé des demandes enregistrés dans la base de données.

## Exemple ##

### Requête ###
```http
GET /v1/demandes?page=1&perPage=10 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 2a916aefe13a6614ce554ed8eeb63165c5cf54295c9d4f28dc14daed27991b9ef6bf48b481aa81e7a9333433a469e752263e266f52b5ce6968528e6ca1f21fccb36e2a7cbb5a1e4dbf0d697345f567c3b1ac9f2bd188bf857e29d91f2811e75d6cece28d4b4914f5caaf96b1d3ea65243044fd8077288315745984d8
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/demandes?perPage=10",
    "demandes": {
        "metadata": {
            "page": 1,
            "pages": 1,
            "page_count": 4,
            "total_count": 4,
            "uris": {
                "first": "/v1/demandes?page=1&perPage=10",
                "self": "/v1/demandes",
                "last": "/v1/demandes?page=1&perPage=10"
            },
            "absolute_uris": {
                "first": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/demandes?page=1&perPage=10",
                "self": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/demandes",
                "last": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/demandes?page=1&perPage=10"
            }
        },
        "instances": [
           {
             "id": "547c40a7c830c67ac4f49de8",
             "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
             "date_demande": "2017-01-20"
             "etat": "en_cours",
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
             "deleted_by": null
    	    },
            {
             "id": "547c40a7c830c67ac4f49de8",
             "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
             "date_demande": "2017-01-20"
             "etat": "en_cours",
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
        	  "deleted_by": null
            },
            {
             "id": "547c40a7c830c67ac4f49de8",
             "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
             "date_demande": "2017-01-20"
             "etat": "en_cours",
             "created_at": "2017-01-20T10:19:19.560Z",
             "updated_at": null,
             "deleted_at": null,
             "created_by": "547c28aec830c67ac4f49de2",
             "updated_by": null,
             "deleted_by": null
            },
            {
             "id": "547c40a7c830c67ac4f49de8",
             "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
             "date_demande": "2017-01-20"
             "etat": "en_cours",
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

# Récupérer une demande #

## Requête ##

| METHODE   |                    URI       |  Paramètres  de URI                           |  Corps de la Requête                         | Réponse
|----------|------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/demandes/:id```     |   *id* l'id du demande a récupérer. |  Vide.                               | Une représentation de la demande demandé.

## Exemple ##

### Requête ###
```http
GET /v1/demandes/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/demandes/547c40a7c830c67ac4f49de8",
    "demande": {
       "id": "547c40a7c830c67ac4f49de8",
       "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
       "date_demande": "2017-01-20"
       "etat": "en_cours",
       "created_at": "2017-01-20T10:19:19.560Z",
       "updated_at": null,
       "deleted_at": null,
       "created_by": "547c28aec830c67ac4f49de2",
       "updated_by": null,
       "deleted_by": null
     }
}
```

# Supprimer une demande #

## Requête ##

| METHODE   |     URI                    |  Paramètres de l'URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| DELETE   |   ```/v1/demandes/:id```   |   *:id* l'id de la demande a supprimer.  |  Vide.                               | Une représentation du demande supprimé.

## Exemple ##

### Requête ###
```http
DELETE /v1/demandes/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/demandes/547c40a7c830c67ac4f49de8",
    "demande": {
       "id": "547c40a7c830c67ac4f49de8",
       "id_patient": "d434e58cafe1ac1ec9662f9a6ecc", 
       "date_demande": "2017-01-20"
       "etat": "en_cours",
       "created_at": "2017-01-20T10:19:19.560Z",
       "updated_at": null,
       "deleted_at": null,
       "created_by": "547c28aec830c67ac4f49de2",
       "updated_by": null,
       "deleted_by": null
     }
}
```

Next [Assureurs](Assureurs)