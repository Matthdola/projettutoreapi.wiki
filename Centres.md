# Résumé #
Le Centre représente un centre medical qui offre des soins médicaux (CHU, Clinique, Polyclinique, CHR etc.).
# Propriétés du Centre #


|     Name             |  Type           |     Description                       |
|----------------------|-----------------|---------------------------------------|
| **id**               | chaine de caractère |  une chaine de 24 caractères qui identifie de façon unique ce centre |
| **nom**             | chaine de caractère | Le nom de ce centre  |
| **ville**      | chaine de caractère | La ville de ce centre |
| **image_file_url**   | chaine de caractère | (*optionnel*) L'URL de l'image du centre|
| **email**     |  chaine de caractère | L'email du centre |
| **telephone**     |  chaine de caractère | Le téléphone du centre |
| **cellulaire**     | chaine de caractère | Le GSM du centre |
| **pays**     | chaine de caractère | Le pays du centre |
| **type**     | chaine de caractère | Le type du centre (CHU, Clinique, PolyClinique, CHR) |
| **specialites**     | chaine de caractère | Les domaines de médecine dans lequel ce centre travaille |
| **created_at**       |  chaine de caractère  | La date de la création de ce centre au format [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601). |
| **updated_at**       |  chaine de caractère   |La date de la dernière modification de ce centre. |
| **deleted_at**       |  chaine de caractère  | La date de la suppression de ce centre. |

# Création d'un centre #

Créer un nouveau centre.

## Requête ##

| METHODE   |     URI                | Paramètres de l'URI     |  Corps de la requête                         | Réponse
|----------|------------------------|---------------------|---------------------------------------|-------------------
| POST     |   ```/v1/centres```   |   Rien.             |  Au moins, les propriétés **nom**, **ville** , **type**, **telephone**      | Une représentation du nouveau centre créer.

## Exemple ##

### Requête ###
```http
POST /v1/centres HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ 
    "nom": “CHU Tokoin", 
    "ville": "Lomé",
    "telephone": “22 23 32 89",
    "email": "chutokoin@gmail.com",
    "type": "CHU"
}
```

### Réponse ###
```json
{
    "status": 201,
    "uri": "/v1/centres",
    "centre": {
        "id": “547c40a7c830c67ac4f49de8",
        "nom": “CHU Tokoin", 
        "ville": "Lomé",
        "telephone": “22 23 32 89",
        "email": "chutokoin@gmail.com",
        "type": “CHU",
        "telephone": “22 23 32 89",
        "cellulaire": "chutokoin@gmail.com",
        “logo_url": “",
        "pays": "",
        “specialites": [],
        "created_at": "2017-01-20T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
}
```

# Modifier un centre #

Modifier les informations d'un centre spécifique.
## Requête ##

| METHODE   |     URI                    |  Paramètres URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| PUT      |   ```/v1/centres/:id```   |   *:id* l'id du centre à modifier.  |  Les propriétés à modifier.            | Une représentation du centre à modifier.

## Exemple ##

### Requête ###
```http
PUT /v1/centres/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ "pays": "TOGO" }
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/centres/547c40a7c830c67ac4f49de8",
    "centre": {
        "id": “547c40a7c830c67ac4f49de8",
        "nom": “CHU Tokoin", 
        "ville": "Lomé",
        "telephone": “22 23 32 89",
        "email": "chutokoin@gmail.com",
        "type": “CHU",
        "telephone": “22 23 32 89",
        "cellulaire": "chutokoin@gmail.com",
        “logo_url": “",
        "pays": "TOGO",
        “specialites": [],
        "created_at": "2017-01-20T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
    
}
```

# Récupérer la lites de tous les centres #
Cette requête retourne un objet contenant un tableau des centres.
 
## Requête ##

| METHODE   |                    URI                                |  Paramètres de URI                           |  Corps de la Requête                         | Réponse
|----------|-------------------------------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/centres?page=<page>&perPage=<per_page>```   |   *page* and *perPage* pour paginer     |  Vide.                               | Un tableau paginé des centres enregistrés dans la base de données.

## Exemple ##

### Requête ###
```http
GET /v1/centres?page=1&perPage=10 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 2a916aefe13a6614ce554ed8eeb63165c5cf54295c9d4f28dc14daed27991b9ef6bf48b481aa81e7a9333433a469e752263e266f52b5ce6968528e6ca1f21fccb36e2a7cbb5a1e4dbf0d697345f567c3b1ac9f2bd188bf857e29d91f2811e75d6cece28d4b4914f5caaf96b1d3ea65243044fd8077288315745984d8
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/centres?perPage=10",
    "centres": {
        "metadata": {
            "page": 1,
            "pages": 1,
            "page_count": 4,
            "total_count": 4,
            "uris": {
                "first": "/v1/centres?page=1&perPage=10",
                "self": "/v1/centres",
                "last": "/v1/centres?page=1&perPage=10"
            },
            "absolute_uris": {
                "first": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/centres?page=1&perPage=10",
                "self": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/centres",
                "last": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/centres?page=1&perPage=10"
            }
        },
        "instances": [
            {
               "id": “547c40a7c830c67ac4f49de8",
               "nom": “CHU Tokoin", 
               "ville": "Lomé",
               "telephone": “22 23 32 89",
               "email": "chutokoin@gmail.com",
               "type": “CHU",
               "telephone": “22 23 32 89",
               "cellulaire": "chutokoin@gmail.com",
               "logo_url": "",
               "pays": "TOGO",
               "specialites": [],
               "created_at": "2017-01-20T10:19:19.560Z",
               "updated_at": null,
               "deleted_at": null,
               "created_by": "547c28aec830c67ac4f49de2",
               "updated_by": null,
               "deleted_by": null
            },
            {
               "id": “547c40a7c830c67ac4f49de8",
               "nom": “CHU Tokoin", 
               "ville": "Lomé",
               "telephone": “22 23 32 89",
               "email": "chutokoin@gmail.com",
               "type": “CHU",
               "telephone": “22 23 32 89",
               "cellulaire": "chutokoin@gmail.com",
               "logo_url": "",
               "pays": "TOGO",
               "specialites": [],
               "created_at": "2017-01-20T10:19:19.560Z",
               "updated_at": null,
               "deleted_at": null,
               "created_by": "547c28aec830c67ac4f49de2",
               "updated_by": null,
               "deleted_by": null
            },
            {
               "id": “547c40a7c830c67ac4f49de8",
               "nom": “CHU Tokoin", 
               "ville": "Lomé",
               "telephone": “22 23 32 89",
               "email": "chutokoin@gmail.com",
               "type": “CHU",
               "telephone": “22 23 32 89",
               "cellulaire": "chutokoin@gmail.com",
               "logo_url": "",
               "pays": "TOGO",
               "specialites": [],
               "created_at": "2017-01-20T10:19:19.560Z",
               "updated_at": null,
               "deleted_at": null,
               "created_by": "547c28aec830c67ac4f49de2",
               "updated_by": null,
               "deleted_by": null
            },
            {
               "id": “547c40a7c830c67ac4f49de8",
               "nom": “CHU Tokoin", 
               "ville": "Lomé",
               "telephone": “22 23 32 89",
               "email": "chutokoin@gmail.com",
               "type": “CHU",
               "telephone": “22 23 32 89",
               "cellulaire": "chutokoin@gmail.com",
               "logo_url": "",
               "pays": "TOGO",
               "specialites": [],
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

# Récupérer un centre #

## Requête ##

| METHODE   |                    URI       |  Paramètres  de URI                           |  Corps de la Requête                         | Réponse
|----------|------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/centres/:id```     |   *id* l'id du centre a récupérer. |  Vide.                               | Une représentation du centre demandé.

## Exemple ##

### Requête ###
```http
GET /v1/centres/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/centres/547c40a7c830c67ac4f49de8",
    "centre": {
               "id": “547c40a7c830c67ac4f49de8",
               "nom": “CHU Tokoin", 
               "ville": "Lomé",
               "telephone": “22 23 32 89",
               "email": "chutokoin@gmail.com",
               "type": “CHU",
               "telephone": “22 23 32 89",
               "cellulaire": "chutokoin@gmail.com",
               "logo_url": "",
               "pays": "TOGO",
               "specialites": [],
               "created_at": "2017-01-20T10:19:19.560Z",
               "updated_at": null,
               "deleted_at": null,
               "created_by": "547c28aec830c67ac4f49de2",
               "updated_by": null,
               "deleted_by": null
     }
}
```

# Supprimer un centre #

## Requête ##

| METHOD   |     URI                    |  Paramètres de l'URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| DELETE   |   ```/v1/centres/:id```   |   *:id* l'id du centre a supprimer.  |  Vide.                               | Une représentation du centre supprimé.

## Exemple ##

### Requête ###
```http
DELETE /v1/centres/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/centres/547c40a7c830c67ac4f49de8",
    "centre": {
               "id": “547c40a7c830c67ac4f49de8",
               "nom": “CHU Tokoin", 
               "ville": "Lomé",
               "telephone": “22 23 32 89",
               "email": "chutokoin@gmail.com",
               "type": “CHU",
               "telephone": “22 23 32 89",
               "cellulaire": "chutokoin@gmail.com",
               "logo_url": "",
               "pays": "TOGO",
               "specialites": [],
               "created_at": "2017-01-20T10:19:19.560Z",
               "updated_at": null,
               "deleted_at": null,
               "created_by": "547c28aec830c67ac4f49de2",
               "updated_by": null,
               "deleted_by": null
     }
}
```

Next [Spécialités](Spécialités)