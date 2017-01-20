# Introduction #
Toutes les requêtes de l'API, à l'exception du Login de l'utilisateur doit fournir dans l'entête un code d'authentification.

The API calls are divided in two groups: (1) Public API calls and (2) Private API calls.
Les requêtes de l'API seront utilisées par les programmeurs pour accéder principalement les Patients, les Médecins, les Assureurs, les Actes médicales et leur prix, les demandes de rendez-vous, les rendez-vous, les centres, les spécialités avec des identifiants bien spécifiques.

# Utilisateur Authentication #

Après la connexion, toutes les requêtes faites par l'utilisateur doivent inclure son token d'authentification dans l'entête de la requête ```X-Auth-Token```.

Avec l'entête ```X-Auth-Token```, le serveur sait qui exécute une requête et si la personne dispose de l'autorisation d'exécuter cette requête.

Ci-dessous, nous avons comment doit se présenter une requête
```http
POST /v1/[resource]{/[:instance]} HTTP/1.1
Host: ec2-54-148-206-6.us-west-2.compute.amazonaws.com
Content-Type: application/json
X-Auth-Token: c8427b48b685525812e8aeb4892ffb7f7f102c59bc744d4f77ce01d47a45b2257f6eb62a88a9c2222137634bcdb7b898e5bfa2f61e22fce756ffb022fb1fb6428740376496f0d5ed9d29bc5a512cf5a09743fe23c7d78e8a601759b6d19063ff8623573abdac6fb0645d98c7d943ecb05f259dfc9bb3de6fb65e7342d2a1
```

Next: [Patients](Patients)