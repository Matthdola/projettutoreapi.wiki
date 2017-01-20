# Résumé #
Le Patient représente un patient qui peut utiliser notre API pour consulter les centres de santé, les spécialités, demander un rendez-vous à un centre ou un médecin.
# Propriétés du Patient #


|     Name             |  Type           |     Description                       |
|----------------------|-----------------|---------------------------------------|
| **id**               | chaine de caractère |  une chaine de 24 caractères qui identifie de façon unique ce patient |
| **nom**             | chaine de caractère | Le nom de ce patient  |
| **prenom**      | chaine de caractère | Le prénom de ce patient |
| **image_file_url**   | chaine de caractère | (*optionnel*) L'URL de l'image du patient|
| **email**     |  chaine de caractère | L'email du patient |
| **telephone**     |  chaine de caractère | Le téléphone du patient |
| **profession**     | chaine de caractère | La profession du patient |
| **assuré**     | oui ou non| Si le patient est assuré ou non |
| **assurance**     |  chaine de caractère | Le nom de l'assurance pour le patient assuré |
| **created_at**       |  chaine de caractère  | La date de la création de ce patient au format [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601). |
| **updated_at**       |  chaine de caractère   |La date de la dernière modification de ce patient. |
| **deleted_at**       |  chaine de caractère  | La date de la suppression de ce patient. |

# Création d'un patient #

Créer un nouveau patient.

## Requête ##

| METHOD   |     URI                | Parametres de l'URI     |  Corps de la requête                         | Réponse
|----------|------------------------|---------------------|---------------------------------------|-------------------
| POST     |   ```/v1/patients```   |   None.             |  Au moins, les propriétés **nom** et **prénom**      | Une réprésentation du nouveau patient créer.

## Exemple ##

### Requête ###
```http
POST /v1/patient HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ 
    "nom": "DOLA", 
    "prenom": "Matthias",
    "telephone": "91746796." 
}
```

### Réponse ###
```json
{
    "status": 201,
    "uri": "/v1/patients",
    "patient": {
        "id": "547c40a7c830c67ac4f49de8",
        "nom": "DOLA",
        "prenom": "Matthias",
        "telephone": null,
        "profession": null,
        "email": null,
        "created_at": "2014-12-01T10:19:19.560Z",
        "updated_at": null,
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": null,
        "deleted_by": null
    }
}
```

# Modifier un patient #

Modifier les informations d'un patient spécifique.
## Requête ##

| METHODE   |     URI                    |  Paramètres URI                           |  Corps de la Requête                         | Réponse
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| PUT      |   ```/v1/patients/:id```   |   *:id* l'id du patient à modifier.  |  Les propriétés à modifier.            | Une représentation du patient à modifier.

## Exemple ##

### Requête ###
```http
PUT /v1/patients/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{ "image_file_url": "http://ec2-54-148-206-6.us-west-2.compute.amazonaws.com/files/trafficlights.png" }
```

### Response ###
```json
{
    "status": 200,
    "uri": "/v1/projects/547c40a7c830c67ac4f49de8",
    "project": {
        "id": "547c40a7c830c67ac4f49de8",
        "nom": "DOLA",
        "prenom": "Matthias",
        "image_file_url": "http://ec2-54-148-206-6.us-west-2.compute.amazonaws.com/files/trafficlights.png",
        "email": null,
        "created_at": "2014-12-01T10:19:19.560Z",
        "updated_at": "2014-12-01T10:38:27.260Z",
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": "547c28aec830c67ac4f49de2",
        "deleted_by": null
    }
}
```

# Retrieve the list of all projects #

This call returns for the given user an object containing an array of projects that he/she hass access to.
 
## Request ##

| METHOD   |                    URI                                |  URI Parameters                           |  Request body                         | Response
|----------|-------------------------------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/projects?page=<page>&perPage=<per_page>```   |   *page* and *perPage* for pagination     |  Empty.                               | A paginated array of projects saved in the database.

## Example ##

### Request ###
```http
GET /v1/projects?page=1&perPage=10 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 2a916aefe13a6614ce554ed8eeb63165c5cf54295c9d4f28dc14daed27991b9ef6bf48b481aa81e7a9333433a469e752263e266f52b5ce6968528e6ca1f21fccb36e2a7cbb5a1e4dbf0d697345f567c3b1ac9f2bd188bf857e29d91f2811e75d6cece28d4b4914f5caaf96b1d3ea65243044fd8077288315745984d8
```

### Response ###
```json
{
    "status": 200,
    "uri": "/v1/projects?perPage=10",
    "projects": {
        "metadata": {
            "page": 1,
            "pages": 1,
            "page_count": 4,
            "total_count": 4,
            "uris": {
                "first": "/v1/projects?page=1&perPage=10",
                "self": "/v1/projects",
                "last": "/v1/projects?page=1&perPage=10"
            },
            "absolute_uris": {
                "first": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/projects?page=1&perPage=10",
                "self": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/projects",
                "last": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/projects?page=1&perPage=10"
            }
        },
        "instances": [
            {
                "id": "55e716f2e4b038bf6173a4ff",
                "name": "MyCumulus",
                "description": "MyCumulus project",
                "image_file_url": "http://ec2-54-149-245-78.us-west-2.compute.amazonaws.com/v1/files/public/Project1_1441281090152.jpeg",
                "template_ids": [
                    "55e71bace4b038bf6173a505",
                    "55e71bf7e4b038bf6173a508"
                ],
                "created_at": "2015-09-02T15:34:10.626Z",
                "updated_at": "2015-09-03T16:08:41.662Z",
                "deleted_at": null,
                "created_by": "54db1930e4b0cd171e2daf96",
                "updated_by": "54db1930e4b0cd171e2daf96",
                "deleted_by": null
            },
            {
                "id": "55dc7c3fe4b038bf6173a48e",
                "name": "ProjectTest",
                "description": "Hello Project",
                "image_file_url": null,
                "template_ids": [
                    "55e470dae4b038bf6173a4d8"
                ],
                "created_at": "2015-08-25T14:31:27.729Z",
                "updated_at": "2015-08-31T15:20:58.945Z",
                "deleted_at": null,
                "created_by": "54db1930e4b0cd171e2daf96",
                "updated_by": "54db1930e4b0cd171e2daf96",
                "deleted_by": null
            },
            {
                "id": "55d1cdede4b038bf6173a398",
                "name": "TestProject4",
                "description": "to test the project",
                "image_file_url": null,
                "template_ids": [
                    "55d339c5e4b038bf6173a3be"
                ],
                "created_at": "2015-08-17T12:05:01.762Z",
                "updated_at": "2015-08-18T13:57:25.018Z",
                "deleted_at": null,
                "created_by": "54db1930e4b0cd171e2daf96",
                "updated_by": "54db1930e4b0cd171e2daf96",
                "deleted_by": null
            },
            {
                "id": "55cdf421e4b038bf6173a34e",
                "name": "TestProject",
                "description": "Test project description",
                "image_file_url": "http://ec2-52-34-90-127.us-west-2.compute.amazonaws.com/v1/files/public/TestProject_1439561043386.png",
                "template_ids": [
                    "55d339d3e4b038bf6173a3bf",
                    "55d339dde4b038bf6173a3c0",
                    "55e47560e4b038bf6173a4e1",
                    "55e83f3fe4b038bf6173a58b"
                ],
                "created_at": "2015-08-14T13:58:57.447Z",
                "updated_at": "2015-09-03T15:43:19.427Z",
                "deleted_at": null,
                "created_by": "54db1930e4b0cd171e2daf96",
                "updated_by": "54db1930e4b0cd171e2daf96",
                "deleted_by": null
            }
        ]
    }
}
```

# Retrieve a project #

## Request ##

| METHOD   |                    URI       |  URI Parameters                           |  Request body                         | Response
|----------|------------------------------|-------------------------------------------|---------------------------------------|-------------------
|    GET   |   ```/v1/projects/:id```     |   *id* the id of the project to retrieve. |  Empty.                               | A representation of the requested project.

## Example ##

### Request ###
```http
GET /v1/projects/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Response ###
```json
{
    "status": 200,
    "uri": "/v1/projects/547c40a7c830c67ac4f49de8",
    "project": {
        "id": "547c40a7c830c67ac4f49de8",
        "name": "Inventory",
        "description": "Inventory of the status of traffic signals, traffic lights, etc.",
        "image_file_url": "http://ec2-54-148-206-6.us-west-2.compute.amazonaws.com/files/trafficlights.png",
        "template_ids": [],
        "created_at": "2014-12-01T10:19:19.560Z",
        "updated_at": "2014-12-01T10:38:27.260Z",
        "deleted_at": null,
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": "547c28aec830c67ac4f49de2",
        "deleted_by": null
    }
}
```

# Delete a project #

## Request ##

| METHOD   |     URI                    |  URI Parameters                           |  Request body                         | Response
|----------|----------------------------|-------------------------------------------|---------------------------------------|-------------------
| DELETE   |   ```/v1/projects/:id```   |   *:id* the id of the project to delete.  |  Empty.                               | A representation of the deleted project.

## Example ##

### Request ###
```http
DELETE /v1/projects/547c40a7c830c67ac4f49de8 HTTP/1.1
Host: ec2-52-34-90-127.us-west-2.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
```

### Response ###
```json
{
    "status": 200,
    "uri": "/v1/projects/547c40a7c830c67ac4f49de8",
    "project": {
        "id": "547c40a7c830c67ac4f49de8",
        "name": "Inventory",
        "description": "Inventory of the status of traffic signals, traffic lights, etc.",
        "image_file_url": "http://ec2-54-148-206-6.us-west-2.compute.amazonaws.com/files/trafficlights.png",
        "template_ids": [],
        "created_at": "2014-12-01T10:19:19.560Z",
        "updated_at": "2014-12-01T10:38:27.260Z",
        "deleted_at": "2014-12-01T10:42:33.345Z",
        "created_by": "547c28aec830c67ac4f49de2",
        "updated_by": "547c28aec830c67ac4f49de2",
        "deleted_by": "547c28aec830c67ac4f49de2"
    }
}
```

Next [Projects - Members](Projects - Members)