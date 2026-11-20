## What is this repository for?

Orthanc deployment demo/test

## Secret files

For obvious security reasons, secret files shall not be included in the repo.  Here is the directory strucutre of these files:

```
secrets
- KC_BOOTSTRAP_ADMIN_PASSWORD.env
- KEYCLOAK_CLIENT_SECRET
- meddream.secret.env
- orthanc-api.secret.json
- ORTHANC__AUTHORIZATION__WEB_SERVICE_PASSWORD
- orthanc-prometheus-pwd-secret
- orthanc-token.secret.env
- SECRET_KEY
```

And sample contents

### KC_BOOTSTRAP_ADMIN_PASSWORD.env

```
KC_BOOTSTRAP_ADMIN_PASSWORD=change-me-keycloak-init-pwd
```

### KEYCLOAK_CLIENT_SECRET

This is obtained from the Keycloak startup logs
```
abcDEF...
```

### meddream.secret.env

```
MEDDREAM_ADMIN_PASSWORD: "change-me-meddream-admin-pwd"
ORTHANC_PWD: "change-me-meddream-pwd"
```

### orthanc-api.secret.json

```
{
    "RegisteredUsers": {
        "meddream-user": "change-me-meddream-pwd",
        "prometheus-user": "change-me-prometheus-pwd"
    }
}
```

### ORTHANC__AUTHORIZATION__WEB_SERVICE_PASSWORD

```
change-me-auth-service-pwd
```


### orthanc-prometheus-pwd-secret

```
change-me-prometheus-pwd
```

### orthanc-token.secret.env

```
USERS={"share-user":"change-me-auth-service-pwd"}
```

### SECRET_KEY

```
change-me-I-m-a-secret-key
```



