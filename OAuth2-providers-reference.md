Common settings to use in `auth_providers` table to activate external OAuth2 providers:


| name         | auth_class           | url   | params |
| -------------|:-------------:       |:----- |:----- |
| github      | BEdita/API.OAuth2     | https://api.github.com/user | `{"provider_username_field": "login","options": {"headerPrefix": "token"}}` |
| google      | BEdita/API.OAuth2     | https://openidconnect.googleapis.com/v1/userinfo | `{"provider_username_field":"sub"}` |
| facebook    | BEdita/API.OAuth2     | https://graph.facebook.com/me | `{"options":{"mode":"query"},"provider_username_field":"id"}` |
| linkedin    | BEdita/API.OAuth2     | https://api.linkedin.com/v2/me?projection=(id,firstName,lastName) | `{"provider_username_field": "id"}` |

