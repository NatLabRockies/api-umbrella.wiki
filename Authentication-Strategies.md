## Overview
The API Umbrella configuration has the following authentication strategies.

```
auth_strategies:
      enabled:
        - github
        - google
        - persona
```

The omniauth library, used by API Umbrella, supports many more [authentication strategies](https://github.com/intridea/omniauth/wiki/List-of-Strategies).

## Specifics
Each authentication strategy has specific considerations.

### Github
The Github authentication strategy needs the following information:

* client_id
* client_secret

To set up the Google authentication strategy:

1. Review and follow the [Github API Basics of Authentication](https://developer.github.com/guides/basics-of-authentication/)
1. The **Homepage URL** should be: \<your-domain.com\>
1. The **Authorization callback URL** on the Github OAuth Application Settings should be: (See [issue #46](https://github.com/NREL/api-umbrella/issues/46))
1. Add your `client_id` and `client_secret` to the **api-umbrella.yml**
1. Restart API Umbrella

### Google

The Google authentication strategy needs the following information:

* client_id
* client_secret

To set up the Google authentication strategy:

1. Review and follow the [Google OAuth for Login documentation](https://developers.google.com/accounts/docs/OAuth2Login#appsetup)
1. The **Redirect URIs** on the Google Developers Console should be: (See [issue #44](https://github.com/NREL/api-umbrella/issues/44))
1. The **Javascript Origins** should be: \<your-domain.com\>
1. Add your `client_id` and `client_secret` to the **api-umbrella.yml**
1. Restart API Umbrella
 


### Mozilla Persona

###