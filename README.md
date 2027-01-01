Simple SAML2 demo app
=====================
Modified Django demo web app from python3-saml library without database.

The app is a SAML 2.0 service provider. It logs in at an identity provider and shows the
attributes, the NameID and the session index of the logged in user. It supports single logout.

Endpoints
---------

| URL           | Description                                                     |
|---------------|-----------------------------------------------------------------|
| `/`           | start page with login and logout                                |
| `/?sso`       | starts the login at the identity provider                       |
| `/?acs`       | assertion consumer service, receives the SAML response          |
| `/?slo`       | starts the single logout                                        |
| `/?sls`       | single logout service, receives the logout request or response  |
| `/metadata/`  | metadata of the service provider for the identity provider      |

The login requests the authentication context `PasswordProtectedTransport` with the comparison
`minimum`.

Security
--------
- The ID of the AuthnRequest is stored in the session of the browser that started the login. The
  ACS accepts only a response whose `InResponseTo` matches it. A response that was issued for
  another browser and an unsolicited (IdP-initiated) response are rejected. This prevents login
  CSRF, where an attacker logs the victim's browser in with the attacker's account.
- The ID is removed from the session when a response arrives, so a session can use a response
  only once. The session is a signed cookie without server-side state: with a copy of the old
  cookie a response can be replayed until it expires (`NotOnOrAfter`, usually a few minutes).
- The IdP must sign the whole response (`wantMessagesSigned: true`), not only the assertion,
  otherwise its `InResponseTo` is not protected. Without this setting the app answers with an
  error instead of starting a login.
- The IdP posts the response from its own site, so the session cookie is `SameSite=None` and
  `Secure` (the demo IdP on the same domain would work without, other IdPs don't). Chrome and
  Firefox accept secure cookies on `http://localhost` as well; Safari or another host over plain
  http don't, use https there.
- After the login the app redirects to the `RelayState` only if it points to this site.
- A missing or malformed SAML message is shown as an error on the page, not answered with a
  server error. The details are only logged.

SAML configuration
------------------
The SAML settings are read from the directory `saml/` next to `apps/`. It is not part of the
repository, because it contains the private key of the service provider.

- `settings.json`: service provider (`sp`) and identity provider (`idp`)
- `advanced_settings.json`: security settings, contact person and organization

See the [python3-saml documentation](https://github.com/SAML-Toolkits/python3-saml#settings) for
the format.

Configuration
-------------
Environment variables:

| Variable                          | Default                    | Description                                   |
|-----------------------------------|----------------------------|-----------------------------------------------|
| `ALLOWED_HOSTS`                   | `saml2.g10f.de`            | comma separated list, localhost is always allowed |
| `SECRET_KEY`                      | random on every start      | Django secret key                             |
| `SESSION_COOKIE_AGE`              | `1800`                     | session lifetime in seconds                   |
| `SESSION_EXPIRE_AT_BROWSER_CLOSE` | `True`                     |                                               |
| `ENABLE_PLAUSIBLE`                | `False`                    | adds the Plausible analytics script           |
| `DOMAIN`                          | `localhost`                | domain for Plausible                          |
| `EMAIL_HOST`, `EMAIL_PORT`        | `localhost`, `25`          | mail server for error mails                   |
| `DEFAULT_FROM_EMAIL`, `SERVER_EMAIL` | `webmaster@g10f.de`     | sender of mails                               |
| `DJANGO_LOG_LEVEL`                | `INFO`                     |                                               |

`DEBUG` is on only with `manage.py runserver`.

Development
-----------
With docker compose (the directory `saml/` is mounted into the container):

    docker compose up --build

The app runs on http://localhost:8000. Without docker:

    /usr/bin/python3.14 -m venv .venv
    .venv/bin/pip install --no-binary lxml,xmlsec -r requirements/dev.txt
    cd apps
    ../.venv/bin/python manage.py runserver

lxml and xmlsec are built from source against the libxml2 of the system, they need the development
packages of libxml2, libxslt and xmlsec1 (see the `Dockerfile`).

Dependencies: `requirements/base.in` holds the direct dependencies, `requirements/base.txt` (installed
in the image) and `requirements/dev.txt` (local, with pip-tools) are generated from the repo root:

    .venv/bin/pip-compile requirements/base.in
    .venv/bin/pip-compile requirements/dev.in

Dependabot proposes updates daily, the Python base image only within 3.14.x. Minor and patch updates are merged when the
tests pass (`.github/workflows/pull-request.yaml`). They are released automatically twice a day, and so are security
updates of the Python packages and updates of Debian (`release.yaml`, only with the repository variable
`AUTO_RELEASE=true`, otherwise a dry run). If the build of such a release fails, start it again:
`gh workflow run ci.yaml --ref X.Y.Z`. Major updates are merged by hand.

Tests (they create their own SAML settings and keys with `openssl` and need neither `saml/` nor an
identity provider):

    cd apps
    ../.venv/bin/python manage.py test

Release
-------
A release is a git tag `X.Y.Z`. It is created with `git release` (a small release script):

    git release patch        # or minor, major, X.Y.Z

It writes the new version to `apps/the_site/__init__.py`, commits it as `release X.Y.Z`,
creates the tag and pushes both. The CI checks that the tag matches `__version__`.

The CI builds the image `ghcr.io/g10f/saml-demo:X.Y.Z` (and `latest`) for amd64 and arm64 and then
starts the deploy: if the secret `DEPLOY_WORKFLOW`
(`owner/repo/workflow-file`) is set, it starts that workflow with the inputs `image` and `version`, using
the secret `DEPLOY_TOKEN`. Without it, e.g. in a fork, nothing is deployed. A push without a tag
does not start the CI.
