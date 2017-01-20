# Résumé #
L'Assureur représente un représentant d'une compagnie d'assurance donnée qui peut utiliser notre API pour consulter les informations concernant les assurances, voir les prescriptions des assureurs aux assurés.
# Propriétés de l'Assureur #


|     Name             |  Type           |     Description                       |
|----------------------|-----------------|---------------------------------------|
| **id**               | chaine de caractère |  une chaine de 24 caractères qui identifie de façon unique cet assureur |
| **nom**             | chaine de caractère | Le nom de cet assureur  |
| **prenom**      | chaine de caractère | Le prénom de cet assureur |
| **image_file_url**   | chaine de caractère | (*optionnel*) L'URL de l'image de cet assureur|
| **email**     |  chaine de caractère | L'email de cet assureur |
| **telephone**     |  chaine de caractère | Le téléphone de cet assureur |
| **profession**     | chaine de caractère | La profession de cet assureur |
| **created_at**       |  chaine de caractère  | La date de la création de cet assureur au format [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601). |
| **updated_at**       |  chaine de caractère   |La date de la dernière modification de cet assureur. |
| **deleted_at**       |  chaine de caractère  | La date de la suppression de cet assureur. |

# Création d'un assureur #

Créer un nouveau assureur.

## Requête ##

| METHODE   |     URI                | Paramètres de l'URI     |  Corps de la requête                         | Réponse
|----------|------------------------|---------------------|---------------------------------------|-------------------
| POST     |   ```/v1/assureurs```   |   Rien.             |  Au moins, les propriétés **nom** et **prénom**      | Une représentation du nouveau assureur créer.

## Exemple ##

### Requête ###
```http
POST /v1/assureurs HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ 
    "nom": "DOLA", 
    "prenom": "Matthias",
    "telephone": "91746796",
    "email": "matthiasdola@gmail.com",
    "profession": "Assureur de NSIA",
}
```

### Réponse ###
```json
{
    "status": 201,
    "uri": "/v1/assureur",
    "assureur": {
        "id": "547c40a7c830c67ac4f49de8",
        "nom": "DOLA", 
        "prenom": "Matthias",
        "telephone": "91746796",
        "email": "matthiasdola@gmail.com",
        "profession": "Assureur de NSIA",
        "created_at": "2017-01-20T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
}
```

# Modifier un assureur #

Modifier les informations d'un assureur spécifique.
## Requête ##

| METHODE   |     URI                    |  Paramètres URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| PUT      |   ```/v1/assureurs/:id```   |   *:id* l'id du assureur à modifier.  |  Les propriétés à modifier.            | Une représentation du assureur à modifier.

## Exemple ##

### Requête ###
```http
PUT /v1/assureurs/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ "image_file_url": "http://ec2-54-148-206-6.us-west-2.compute.amazonaws.com/files/trafficlights.png" }
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/assureurs/547c40a7c830c67ac4f49de8",
    "assureur": {
        "id": "547c40a7c830c67ac4f49de8",
        "nom": "DOLA", 
        "prenom": "Matthias",
        "telephone": "91746796",
        "email": "matthiasdola@gmail.com",
        "profession": "Assureur generaliste",
        "created_at": "2017-01-20T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
    
}
```

# Récupérer la lites de tous les assureurs #
Cette requête retourne un objet contenant un tableau des assureurs.
 
## Requête ##

| METHODE   |                    URI                                |  Paramètres de URI                           |  Corps de la Requête                         | Réponse
|----------|-------------------------------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/assureurs?page=<page>&perPage=<per_page>```   |   *page* and *perPage* pour paginer     |  Vide.                               | Un tableau paginé des assureurs enregistrés dans la base de données.

## Exemple ##

### Requête ###
```http
GET /v1/assureurs?page=1&perPage=10 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 2a916aefe13a6614ce554ed8eeb63165c5cf54295c9d4f28dc14daed27991b9ef6bf48b481aa81e7a9333433a469e752263e266f52b5ce6968528e6ca1f21fccb36e2a7cbb5a1e4dbf0d697345f567c3b1ac9f2bd188bf857e29d91f2811e75d6cece28d4b4914f5caaf96b1d3ea65243044fd8077288315745984d8
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/assureurs?perPage=10",
    "assureurs": {
        "metadata": {
            "page": 1,
            "pages": 1,
            "page_count": 4,
            "total_count": 4,
            "uris": {
                "first": "/v1/assureurs?page=1&perPage=10",
                "self": "/v1/assureurs",
                "last": "/v1/assureurs?page=1&perPage=10"
            },
            "absolute_uris": {
                "first": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/assureurs?page=1&perPage=10",
                "self": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/assureurs",
                "last": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/assureurs?page=1&perPage=10"
            }
        },
        "instances": [
            {
              "id": "547c40a7c830c67ac4f49de8",
              "nom": "DOLA", 
              "prenom": "Matthias",
              "telephone": "91746796",
              "email": "matthiasdola@gmail.com",
              "profession": "Assureur generaliste",
              "created_at": "2017-01-20T10:19:19.560Z",
              "updated_at": null,
              "deleted_at": null,
              "created_by": "547c28aec830c67ac4f49de2",
              "updated_by": null,
              "deleted_by": null
            },
            {
              "id": "547c40a7c830c67ac4f49de8",
              "nom": "DOLA", 
              "prenom": "Matthias",
              "telephone": "91746796",
              "email": "matthiasdola@gmail.com",
              "profession": "Assureur generaliste",
              "created_at": "2017-01-20T10:19:19.560Z",
              "updated_at": null,
              "deleted_at": null,
              "created_by": "547c28aec830c67ac4f49de2",
              "updated_by": null,
              "deleted_by": null
            },
            {
              "id": "547c40a7c830c67ac4f49de8",
              "nom": "DOLA", 
              "prenom": "Matthias",
              "telephone": "91746796",
              "email": "matthiasdola@gmail.com",
              "profession": "Assureur generaliste",
              "created_at": "2017-01-20T10:19:19.560Z",
              "updated_at": null,
              "deleted_at": null,
              "created_by": "547c28aec830c67ac4f49de2",
              "updated_by": null,
              "deleted_by": null
            },
            {
              "id": "547c40a7c830c67ac4f49de8",
              "nom": "DOLA", 
              "prenom": "Matthias",
              "telephone": "91746796",
              "email": "matthiasdola@gmail.com",
              "profession": "Assureur generaliste",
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

# Récupérer un assureur #

## Requête ##

| METHODE   |                    URI       |  Paramètres  de URI                           |  Corps de la Requête                         | Réponse
|----------|------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/assureurs/:id```     |   *id* l'id de l’assureur a récupérer. |  Vide.                               | Une représentation du assureur demandé.

## Exemple ##

### Requête ###
```http
GET /v1/assureurs/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/assureurs/547c40a7c830c67ac4f49de8",
    "assureur": {
         "id": "547c40a7c830c67ac4f49de8",
         "nom": "DOLA", 
         "prenom": "Matthias",
         "telephone": "91746796",
         "email": "matthiasdola@gmail.com",
         "profession": "Assureur generaliste",
         "created_at": "2017-01-20T10:19:19.560Z",
         "updated_at": null,
         "deleted_at": null,
         "created_by": "547c28aec830c67ac4f49de2",
         "updated_by": null,
         "deleted_by": null
     }
}
```

# Supprimer un assureur #

## Requête ##

| METHOD   |     URI                    |  Paramètres de l'URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| DELETE   |   ```/v1/assureurs/:id```   |   *:id* l'id du assureur a supprimer.  |  Vide.                               | Une représentation du assureur supprimé.

## Exemple ##

### Requête ###
```http
DELETE /v1/assureurs/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Réponse ###
```json
{
    "status": 200,
    "uri": "/v1/assureurs/547c40a7c830c67ac4f49de8",
    "assureur": {
         "id": "547c40a7c830c67ac4f49de8",
         "nom": "DOLA", 
         "prenom": "Matthias",
         "telephone": "91746796",
         "email": "matthiasdola@gmail.com",
         "profession": "Assureur generaliste",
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