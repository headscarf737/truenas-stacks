# Immich

## OAuth2

Enable OAuth in **Administration > Settings > OAuth**.

| Setting       | Value                                                   |
| ------------- | ------------------------------------------------------- |
| Client ID     | `IMMICH_ID` from Authelia                               |
| Client Secret | Plaintext secret from [Auth](../auth/SETUP.md#authelia) |
| Button Text   | Sign in with Authelia                                   |

After verifying OAuth login works, you can disable passkey and password login.

## Basic Auth

To protect the public facing Immich instance, basic auth is enforced. Generate a password hash using the following command:

```bash
htpasswd -nbB <username> <password>
```

Set `IMMICH_BASIC_AUTH_USERS` in `.env` to the complete `username:hash` output, enclosed in single quotes.
