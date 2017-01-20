Il est possible d'uploader et télécharger des fichiers du serveur MBA

# Upload
Pour uploader un fichier, d'abord le fichier doit être encoder en base 64. La chaine de caractère obtenu sera passé dans le corps de la réponse
## Request
| METHODE   |     URI                |  Paramètre de l'URI     
|----------|------------------------|---------------------
| POST     |   ```/v1/files```      | Rien.               

### Corps de la Requête
```http
POST /v1/patients HTTP/1.1
Host: ec2-52-28-212-177.eu-central-1.compute.amazonaws.com
X-Auth-Token: 16b353d1207682b0bd4a4e156d5eee64649f5a7e8169fa4ec4c7ff972c29fa6efd26b1637804459ed4674d364a7a4dec2e43746f2322ab391e0d2ce5feb2894392ea50be28349ad70b723cbe98fd8eee47758d167ad8e21e846a34d92634cd90177d434e58cafe1ac1ec9662f9a6ecc33e89c3c926b2bccee0ac23
Content-Type: application/json

{
    "filename" : "image.png", 
    "base64_encoded_content" : "iVBORw0KGgoAAAANSUhEUgAAADUAAAAbCAI...    "
}
```

* **filename** Le nom du fichier.
* **base64_encoded_content** Le contenu du fichier en base 64.


### Réponse

```json
{
    "status" : 200, 
    "uri" : "/v1/files", 
    "file" : {
        "name" : "image.png", 
        "download_url" : "http://ec2-52-28-212-177.eu-central-1.compute.amazonaws.com/v1/files/Test.png"
    }
}
```

# Télécharger
## Request
| METHODE   |     URI                |  Paramètres de l'URI     | Corps de la Requête |
|----------|------------------------|----------------------|------------|
| GET      |   ```/v1/files/:filename```     | *:filename* Le nom du fichier à télécharger | Vide |

### Corps de la Requête
```http
POST /v1/files/1463068417313_image.png HTTP/1.1
Host: ec2-52-28-212-177.eu-central-1.compute.amazonaws.com
X-Auth-Token: d364f6355b92f7f5a8fdfa3baaaa52bc36e3114661fcaa7612ffac2a0bc19379ca27277821514585acdc656c2bcedeb630d9473608ce137c1fdf5a7325e2db5f1c92fb439c237bbbacded29e56e4b3a35ac1933c3e17a1beb58ec6536599fa6b70ac59af96d3332c2410142472a402d5be4fef3e95142c119

```



### Réponse
```
Si le fichier est trouvé, le téléchargement va commencé immédiatement 
```
   

Next [Error Codes](Error Codes)