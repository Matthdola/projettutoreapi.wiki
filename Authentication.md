# Introduction #

All API calls, with the exception of User Login and MyCumulus Administrator Login, must provide in the header an authentication code.
The API calls are divided in two groups: (1) Public API calls and (2) Private API calls.
The Public group, as the name says, will be made public and can be used by programmers to access mainly Projects, Templates and Features of users whose credentials (user id and password) are known by the programmer.
The Private group is reserved for MyCumulus Administrators to access data that is not accessible by users directly.

The MyCumulus website must use the users authentication for Public API calls and use a MyCumulus SystemAdministrator authentication for all private API calls.


# User Authentication #

After login, all requests made by a user should include his authentication token in the request header ```X-Auth-Token```.

With the ```X-Auth-Token``` header, the server knows who is making the request and whether the user has the permission to execute that request.

Below is how an authenticated request should look like

```http
POST /v1/[resource]{/[:instance]} HTTP/1.1
Host: ec2-54-148-206-6.us-west-2.compute.amazonaws.com
Content-Type: application/json
X-Auth-Token: c8427b48b685525812e8aeb4892ffb7f7f102c59bc744d4f77ce01d47a45b2257f6eb62a88a9c2222137634bcdb7b898e5bfa2f61e22fce756ffb022fb1fb6428740376496f0d5ed9d29bc5a512cf5a09743fe23c7d78e8a601759b6d19063ff8623573abdac6fb0645d98c7d943ecb05f259dfc9bb3de6fb65e7342d2a1
```


# MyCumulus Administrator Authentication #

After login, all private API requests made by the MyCumulus Administrator should include his authentication token in the request header ```X-Admin-Auth-Token```.

With the ```X-Admin-Auth-Token``` header, the server knows who is making the request and whether the MyCumulus Administrator has the permission to execute that request.

Below is how an authenticated request should look like

```http
POST /v1/[resource]{/[:instance]} HTTP/1.1
Host: ec2-54-148-206-6.us-west-2.compute.amazonaws.com
Content-Type: application/json
X-Admin-Auth-Token: bdac6fb0645d98c7d943ecb05f259dfc9bb3de6fb65e7342d2a1c2222137634bcdb7b898e5bfa2f61e22fce756ffb022fb1fb6428740376496f0d5ed9d29bc5a512cf5a09743fe23c7d78e8a601759b6d19063ff8623573abdac6fb0645d98c7d943ecb05f259dfc9bb3de6fb65e7342d2a1e756ffb022fb1fb6429bc5ac
```

Next: [Patients](Patients)