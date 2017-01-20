| Code d'erreur    | Explication
|---------------|-------------------
| 23            | **Form Processing Error**. The form passed in the request body is invalid. More details should be available in the error message.
| 41            | Entête ```X-Auth-Token``` manquant dans la requête.
| 42            | **Invalid credentials**. Tentative de connexion avec un nom d'utilisateur et/ou un mot de passe invalide.
| 54            | **Permission denied**. L'utilisateur essai d'exécuter une requête, mais ne possède pas les autorisation pour accomplir cette requête.
| 57            | **Session active**. The user attempted to log in, but his session was already active.
| 64            | **Not found**. The resource has not been found on the server.
| 75            | **File not found**. The requested file has not been found on the server.
| 78            | **Invalid Content-Type**. The ```Content-Type``` header is missing or is not set to the correct value. More details should be available in the error message.
| 82            | **Duplicate resource**. Attempted to create a resource which already exists on the server.
| 87            | **Session expired**. The user attempted a request, but his session was expired.
| 96            | **Feature class not found**. The requested feature class does not exist on the server.
| 104           | **Invalid token**. Le token d'authentication(activation, etc) de l'utilisateur n'est pas valide.
| 128           | **Unexpected** or **Unknown**. Une erreur inatendue