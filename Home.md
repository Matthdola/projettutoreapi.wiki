L'API REST permet de demander des données sur le serveur MBA(Medial Base Appointement) a propos des utilisateurs, patients, médecins, centres, spécialités de médecins, assureurs.

L'API est strictement basé sur le principle REST. Tout language de programmation peut être utilisé pour interagir avec l'API. Il sera facile de tester les applications, par exemple en utilisant le navigateur pour accéder directement aux URLs, en utilisant des arguments en ligne de commandes comme cURL or une extension du navigateur comme POSTMAN

# A propos de HTTP (HyperText Transfer Protocol) and REST (REpresentational State Transfer) #
Les articles de wikipedia sont très interessants pour [HTTP]
(http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) et [REST](http://en.wikipedia.org/wiki/Representational_state_transfer).

# Aperçu #
Toutes les requêtes et réponses sont formatés en [JSON](http://en.wikipedia.org/wiki/JSON).

Toutes les réponses contiennent au moins deux(2) propriétés

* **status** Le [Code de status HTTP](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) de la réponse.
* **uri** L' [URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier) de la resource demandée.

If there was an error executing the request, the response will contain (in addition of status and URI) a property error which contains 2 fields

S'il y avait une erreur en exécutant la requête, la réponse contiendra (en plus du status et l'URI) une propriété error qui contient deux champs

* **code** le code de l'erreur (see [Error codes](error-codes) pour la liste des codes d'erreurs et leur explication).
* **message** une description de ce qui s'est passé sur le serveur.

# La documentation de l'API MBA

* [Authentication](Authentication)
* [Users](Users)
* [Patients](Patients)
* [Medecins](Medecins)
* [Assureurs](Assureur)
* [Demandes](Demandes) 
* [Rendez-vous](Rendez-vous)
* [Spécialités](Spécialités)
* [Centres](Centres)
* [Assurance](Assurances)
* [Actes medicales](Actes medicales)
* [Error Codes](Error Codes)