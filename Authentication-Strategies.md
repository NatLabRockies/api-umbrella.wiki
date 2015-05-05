## Overview

To login to the API Umbrella admin, the following authentication strategies are enabled by default:

- [GitHub](https://developer.github.com/v3/oauth/)
- [Google](https://developers.google.com/accounts/docs/OAuth2Login)
- [Mozilla Persona](https://login.persona.org/about)

In addition, API Umbrella ships with the following optional authentication strategies that can be enabled:

- [CAS](https://github.com/dlindahl/omniauth-cas)
- [Facebook](https://developers.facebook.com/docs/reference/dialogs/oauth/)
- [LDAP](https://github.com/intridea/omniauth-ldap)
- [MAX.gov](https://max.gov)
- [MyUSA](https://my.usa.gov)

To enable additional authentication strategies, enable them in the `/etc/api-umbrella/api-umbrella.yml` configuration file:

```yaml
web:
  admin:
    auth_strategies:
      enabled:
        - cas
        - facebook
        - github
        - google
        - ldap
        - max.gov
        - myusa
        - persona
```

API Umbrella uses the OmniAuth library, which supports many more [authentication strategies](https://github.com/intridea/omniauth/wiki/List-of-Strategies). If you would like additional strategies to be shipped with the default API Umbrella installation, please [open an issue](https://github.com/NREL/api-umbrella/issues).

## Specifics
Each authentication strategy has specific considerations.

### Mozilla Persona

Mozilla Persona should work without any additional configuration.

### GitHub
The GitHub authentication strategy needs the following information:

* client_id
* client_secret

To set up the GitHub authentication strategy:

1. Review and follow the [Github API Basics of Authentication](https://developer.github.com/guides/basics-of-authentication/)
1. Login to your account and create a [new application](https://github.com/settings/applications/new).
1. The **Homepage URL** should be: `https://yourdomain.com` (use the domain where API Umbrella is deployed)
1. The **Authorization callback URL** should be: `https://yourdomain.com/admins/auth/github/callback`
1. Add your `client_id` and `client_secret` to `/etc/api-umbrella/api-umbrella.yml`:

  ```yaml
  web:
    admin:
      auth_strategies:
        github:
          client_id: YOUR_CLIENT_ID_HERE
          client_secret: YOUR_CLIENT_SECRET_HERE
  ```
1. Restart API Umbrella

### Google

The Google authentication strategy needs the following information:

* client_id
* client_secret

To set up the Google authentication strategy:

1. Review and follow the [Google OAuth for Login documentation](https://developers.google.com/accounts/docs/OAuth2Login#appsetup)
1. Login to the [Google API Console](https://code.google.com/apis/console).
1. Navigate to **APIs & auth** > **APIs** and make sure the **Contacts API** and the **Google+ API** are turned on.
1. Navigate to **APIs & auth** > **Credentials** and under the **OAuth** section click **Create new Client ID**.
1. The **Application Type** should be: **Web application**.
1. The **Authorized Javascript Origins** should be: `https://yourdomain.com` (use the domain where API Umbrella is deployed)
1. The **Authorized Redirect URIs** should be: `https://api.example.com/admins/auth/google_oauth2/callback`
1. Add your `client_id` and `client_secret` to the **api-umbrella.yml**:

  ```yaml
  web:
    admin:
      auth_strategies:
        google:
          client_id: YOUR_CLIENT_ID_HERE
          client_secret: YOUR_CLIENT_SECRET_HERE
  ```
1. Restart API Umbrella

### LDAP

The LDAP authentication strategy requires the options documented by [omniauth-ldap](https://github.com/intridea/omniauth-ldap). The hash of options can be configured in the `api-umbrella.yml` file like:

```yaml
web:
  admin:
    auth_strategies:
      ldap:
        options:
          host: 10.101.10.1
          port: 389
          base: dc=intridea, dc=com
```

### CAS

The CAS authentication strategy requires the options documented by [omniauth-cas](https://github.com/dlindahl/omniauth-cas). The hash of options can be configured in the `api-umbrella.yml` file like:

```yaml
web:
  admin:
    auth_strategies:
      cas:
        options:
          host: example.org
```