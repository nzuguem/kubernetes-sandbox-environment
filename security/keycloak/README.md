# [Keycloak][keycloak-doc]

## Késako ?

Keycloak is an Open Source Identity and Access Management solution: Single Sign-On, identity brokering and social login, user federation (LDAP, Active Directory), and standard protocols (OpenID Connect, OAuth 2.0, SAML 2.0).

Since version 17, Keycloak runs on [Quarkus][keycloak-quarkus-doc] (the WildFly distribution is gone). It is installed here with the [keycloakx][keycloakx-chart] Helm chart, backed by the sandbox [PostgreSQL](../../datastores/postgresql).

## Install

```bash
mise run security:keycloak:install
```

The task :

- installs PostgreSQL (dependency) and creates the `keycloak` database
- imports the [sandbox](sandbox.realm.json) realm at startup (from the `keycloak-realms` ConfigMap)
- exposes Keycloak on `http://keycloak.$CONTROL_PLANE_IP.nip.io`

`CONTROL_PLANE_IP` (the kind control plane IP, on which ingress-nginx listens) is exported in every shell at cluster creation. This host is reachable :

- from the pods: the OIDC issuer (`http://keycloak.<CONTROL_PLANE_IP>.nip.io/realms/sandbox`) is the same for in-cluster and external clients, unlike `*.127.0.0.1.nip.io`, which resolves to the pod itself
- from the host browser, through the SOCKS proxy : see [Browse the cluster services](../../README.md#browse-the-cluster-services)

| What | URL | Credentials |
| --- | --- | --- |
| Admin console | `http://keycloak.<CONTROL_PLANE_IP>.nip.io/admin` | `admin` / `admin` |
| Account console (realm `sandbox`) | `http://keycloak.<CONTROL_PLANE_IP>.nip.io/realms/sandbox/account` | `demo` / `demo` |

The `sandbox` realm contains :

- the user `demo` / `demo`, with the realm role `sandbox-user`
- the public client `sandbox-app` (Authorization Code + PKCE on `http://localhost:*` and `http://*.nip.io/*`, and Direct Access Grants for testing)

## Test

### Get a token (Resource Owner Password Credentials, testing only)

```bash
curl -s -d client_id=sandbox-app -d username=demo -d password=demo -d grant_type=password \
  "http://keycloak.$CONTROL_PLANE_IP.nip.io/realms/sandbox/protocol/openid-connect/token" \
  | jq -r .access_token | cut -d. -f2 | base64 -d 2>/dev/null | jq .
```

The decoded token contains `"preferred_username": "demo"` and `"iss": "http://keycloak.<CONTROL_PLANE_IP>.nip.io/realms/sandbox"`.

### OIDC discovery from a pod

```bash
kubectl run curl -it --rm --restart=Never --image=curlimages/curl -- \
  curl -s "http://keycloak.$CONTROL_PLANE_IP.nip.io/realms/sandbox/.well-known/openid-configuration"
```

## Uninstall

```bash
mise run security:keycloak:uninstall
```

<!-- Links -->
[keycloak-doc]: https://www.keycloak.org/documentation
[keycloak-quarkus-doc]: https://www.keycloak.org/migration/migrating-to-quarkus
[keycloakx-chart]: https://github.com/codecentric/helm-charts/tree/master/charts/keycloakx
