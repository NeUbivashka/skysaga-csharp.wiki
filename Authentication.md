# Authentication

How a player gets from the launcher's login box into a world: the launcher login, the token the
launcher hands to the client, the client's own session token, and how the game server learns
which account is connected.

## Flow

1. The launcher posts the username and password to `ws_host` and gets a **launcher token**.
2. The launcher starts `SkySaga.exe` with `auth="<launcher token>"`.
3. The client exchanges the launcher token for a **session token** and sends it in the
   `X-RWPVT` header of every web request from then on.
4. The client asks for its character (`characters/_active`), creates it if there is none, and
   joins a game server.
5. The game server sends RPC 85 GetUserToken; the client answers with RPC 86 SetUserToken
   carrying the session token. The server maps the token to the account.

## Launcher (Launcher.exe 36731)

The launcher is a .NET program shipped with a PDB. The login runs in `Main.bgwLogin_DoWork`.
With the setting `sgauth` True (or the `AlwaysUseSGAuth` command-line option) it logs in over
HTTP; with `sgauth` False it does no login and passes `username` and `password` to the client
instead. The 36731 launcher has no TCP login: the inherited `SmilegateAuth` stub on port 10106
is not used by it.

### Login request

`POST {ws_host}/api/authentication/sgauth/credentials/_login`, `Content-Type: application/json`:

```json
{"username": "name", "password": "secret"}
```

The answer on success (HTTP 200), `Main.LoginResult`:

```json
{
  "token": {"tokenId": "…", "refreshingTokenId": "…", "timeout": 86400},
  "principal": "name",
  "legals": {"acceptedVersion": 1, "currentVersion": 1, "currentTermsAndConditionsUrl": "…"},
  "accountActions": {"actionRequired": false, "updatePassword": false,
                     "updateCharacterName": false, "ticketId": ""}
}
```

The login counts as successful only when `acceptedVersion` equals `currentVersion` and both
`updatePassword` and `updateCharacterName` are false. The launcher keeps `token.tokenId`.

- **Legals.** If the versions differ, the launcher shows `currentTermsAndConditionsUrl` in a
  dialog. On accept it posts `{"acceptedVersion": N}` to
  `/api/authentication/sgauth/_acceptLegals` with the header `X-RWPVT: <tokenId>` and reads the
  same LoginResult.
- **updatePassword** shows "update your password" and logs out.
- **updateCharacterName** opens the setting `reset_char_name_link` formatted with `ticketId`.

### Login errors

On a non-200 answer the launcher reads `{"errorCode": N}` from the body.

| HTTP | errorCode | Launcher text |
|---|---:|---|
| 401 | 10005 | wrong password; adds a "forgot password" link to `reset_password_link` |
| 401 | other | unexpected error |
| 403 | 10042 | game offline |
| 403 | 10071 | account details incomplete; adds `account_link` |
| 403 | 42001 | not available in your region |
| 403 | 10050, 10051 | wait for an invite |
| 403 | 10052 | banned |
| 403 | 10074 | update your password |
| 404 | 10004 | credentials missing |
| 412 | any | invalid e-mail |

### Launching the client

Before starting the game the launcher logs in again with the stored username and password, so
every launch gets a fresh token. It starts `Client\SkySaga.exe` with `key="value"` arguments:

| Argument | Value |
|---|---|
| `auth` | the LoginResult `token.tokenId` (sgauth only) |
| `username`, `password` | the login fields (without sgauth only) |
| `ws_host`, `ws_port` | host and port of the `ws_host` setting |
| `allowim` | `0` |
| `language` | the language picked in the launcher, if any |
| `dataCentreSpecific` | data centres sorted by ping, comma separated |

### Links

| Setting | Used by |
|---|---|
| `signup_link` | the Register button on the login panel (default `https://www.skysaga.com`) |
| `reset_password_link` | the "forgot password" link under the login box and in the 10005 error |
| `account_link` | the 10071 error |

The launcher opens them with `Process.Start`, so they open in the default browser. They are
user-scoped settings: a `user.config` in the user's local application data overrides
`Launcher.exe.config`.

## Client

### Session token

The client exchanges the launcher token (stub `FUN_008164E0`):

`POST /api/authentication/sgauth/_convertLauncherToken`

```json
{"params": {"token": "<launcher token>"}}
```

It reads `result.tokenId`, `result.refreshingTokenId` and `result.timeout`. If this request
fails the client reports error 17002, "Failed to authenticate with login server".

The session token goes into the client's header list under `X-RWPVT` (`FUN_00C103B0`). Every
web request carries the list (`FUN_00C18270`), so `X-RWPVT` is how the web services know the
account.

`timeout` is in **seconds**: after a refresh the client logs "Token Refresh successful, next
refresh in %d" and waits `timeout × 1000` ms (`FUN_00C104C0`). A failed refresh logs "Failed to
re-acquire token, retry" and tries again in 10 s. A successful refresh replaces `X-RWPVT` and
sends RPC 86 SetUserToken with the new token to the game server (`FUN_007157B0`, "Token
Refreshed, sending updated"). The refresh request is `POST /api/authentication/tokens/refresh`
(`FUN_00C10470`); its body is not traced.

The client also posts to `/api/authentication/applications/names/login` at start and reads a
token object from `result`; the header `X-RWPVTP` (`FUN_00861CF0`) is likely where it goes. Its
use is not traced.

### Character

| Request | Body | Answer |
|---|---|---|
| `GET /api/persistent-record/characters/_active` | none | `{"result": {"character": null}}` when the account has no character, else `{"result": {"character": C, …C}}` |
| `POST /api/persistent-record/characters/_create` | `{"params": {}}` (`FUN_008138E0`) | `{"result": {"characterUUID": "…"}}` |
| `POST /api/account/get` | | `{"result": {"keySubset": {"RESERVED_NAME": "…"}}}` |
| `POST /api/account/name/checkName` | `{"params": {"name": "…"}}` (`FUN_00811710`, key at `0x01252E60`) | booleans `valid`, `profane`, `containsNotAllowedCharacters`, `alreadyExists` |

`C` is `{"uuid", "name", "homeBiome", "positionInList"}`. With no character the answer must
still be a success: an error here keeps the client away from character creation. The 36731
client does not call `_create` after `character: null`: it joins the world without a character
uuid.

`_create` carries no name. The client reads `RESERVED_NAME` and offers it in the character
creator; the player can type another name. The creator checks the name with `checkName` before
it sends RPCSaveCharacterName to the game server (GameState_CharacterCreation callback
`FUN_00810C00`); `FUN_00811360` reads the four keys as JSON booleans.

### RPC 85 GetUserToken (server to client)

No payload. Reader `FUN_007F4980` reads nothing; handler `FUN_007D2D70` logs "Server Asked for
Token, responding" and sends RPC 86 with the current `X-RWPVT` value.

### RPC 86 SetUserToken (client to server)

Stub `FUN_00717E40`, wire id `DC`.

| Field | Encoding |
|---|---|
| token | string (`FUN_00718AC0`, the same writer as the ClientConnected ticket) |

Sent in answer to RPC 85 and after every token refresh.

### ClientConnected UUID

The optional UUID at the end of [ClientConnected](Connection#clientconnected-3) comes from
`FUN_00715140` on the object at `DAT_0143785C`. What it identifies is not confirmed; the
emulator logs it next to the account found by RPC 86.

## In the emulator

`Servers/Alpha10/SkySaga.Auth` is the account service. Everything in this section is the
emulator's own design, not recovered from the original servers.

### Services

| Service | Port | Role |
|---|---:|---|
| `SkySaga.Auth` | 5100 | account site and the authentication, account and character API |
| `server.py` | 5001 | `ws_host`; passes every request under `/api/authentication/`, `/api/account/` and `/api/persistent-record/characters/` to `SkySaga.Auth` unchanged, with `Content-Type`, `X-RWPVT` and `X-RWPVTP` |
| `SkySaga.Game` | 444 | sends RPC 85 after SetConnectionTimeout and looks the RPC 86 token up in the database |

The launcher's `signup_link`, `reset_password_link` and `account_link` point to the account
site: `/register`, `/reset` and `/account`.

### Account site

- `/register`: e-mail, username and password. The character is named and shaped in the game.
- `/login`, `/logout`: a cookie session for the site only.
- `/account`: account facts, password change, "sign out everywhere".
- `/reset`: sets a new password with a reset code from an admin.

The launcher's login box (labelled Email) and the site accept the e-mail or the username.

| Field | Rule |
|---|---|
| E-mail | a valid address up to 254 characters, compared in lower case, one account per address |
| Username | 3–32 of `A–Z a–z 0–9 _ . -`, unique without regard to case |
| Character name (`checkName`) | 3–16 of `A–Z a–z 0–9 _`, starting with a letter, not used by another account's character |
| Password | 8–128 characters, not equal to the username |

### E-mail storage

Nobody reading the database or the admin panel sees an address.

- `accounts.email_protected`: the lower-case address encrypted with ASP.NET Core Data
  Protection (purpose `SkySaga.Auth.Email`).
- `accounts.email_index`: HMAC-SHA256 of the lower-case address, used to find the account at
  login and to keep addresses unique. The 32-byte HMAC key is in `auth-keys/email-index.key`,
  itself encrypted with Data Protection.
- `accounts.email_hint`: the masked form, first letter and domain (`m***@mail.com`), the only
  form the admin panel shows. Logs mask addresses the same way.
- The Data Protection keys are in `SkySaga.Game/Data/auth-keys`, outside the database, and on
  Windows are encrypted with DPAPI for the Windows user that runs `SkySaga.Auth`. Without that
  folder and that user the addresses can be neither read nor matched at login.
- Accounts from before e-mail (the owner account) log in with the username and can add an
  address on `/account`, confirmed with the password.

### Passwords and tokens

- Passwords are stored as Argon2id, 64 MiB, 3 iterations, 4 lanes, 16-byte salt, 32-byte hash,
  encoded `$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>` (Base64).
- Tokens are 32 random bytes as 64 lowercase hex digits. Only their SHA-256 is stored, in
  `auth_sessions.token_hash` and `refresh_hash`.
- A launcher token lives 12 hours and is used once: `_convertLauncherToken` deletes it and
  issues a game session.
- A game session is sent with `timeout` 86400 and lives twice that. A refresh accepts the
  refresh token (`params.token` or `refreshingTokenId` in the body) or the session token in
  `X-RWPVT`, deletes the old session and issues a new pair.
- Five wrong passwords lock the account for 5 minutes. Unknown accounts and wrong passwords
  give the same 401/10005. Login requests are limited to 30 a minute per address.
- A banned account gets 403/10052 at login and its sessions stop working.
- Changing or resetting the password, and "sign out everywhere", delete every session of the
  account and change `accounts.security_stamp`, which ends the site's cookie sessions.
- Reset codes are 10 random bytes as 20 hex digits, stored as SHA-256 in `password_resets`,
  valid 24 hours, one use. The admin panel's Accounts page makes one, and so does
  `SkySaga.Auth reset-code <username>` on the command line.

### Characters

- `_active` makes the account's character when it has none, since the client goes on without
  calling `_create`. `_create` does the same if it is called. The new character has the
  username as its name, or
  `<username>_NNNN` with four random digits if a character already has that name.
- `account/get` answers with the account's character name as `RESERVED_NAME`, or the username
  when there is no character yet.
- RPCSaveCharacterName sets the real name. The game server keeps the old name if another
  character already has the new one.

### Error answers to the client

Requests without a valid session token get HTTP 401 with
`{"Error": {"code": 10005, "message": "", "detail": ""}, "errorCode": 10005}`.
`characters/list` with no character answers 200 with error code 11001.

### One session per character

When a character logs in on a new connection, the server ends its other connections: it saves the
player, removes the entity and sends QuitGame. A connection that was just sent to another world
gets no QuitGame, because the same client is travelling. Without this rule two sessions overwrite
each other's save, and items are lost or duplicated.

The client has the web error 17018 ("logged in from another location"), so the original service
allowed one login as well. Ending the old session with QuitGame is an emulator choice.

### Each connection plays its own character

- RPC 86 SetUserToken looks the token up in `auth_sessions` and gives the connection the
  character the client named in ClientConnected, if that character belongs to the token's
  account. A token of another account later on the same connection is ignored.
- When the client finishes the initial sync, the server builds the player from that
  character's save. A connection with no character gets QuitGame and no world.
- A character that has never been played (no `last_seen_at`, not customised, empty inventory)
  starts like a new player: starter inventory, default health.
- Saves are kept and written per character.
- Which world a connection plays in, and who owns it, is described in
  [Worlds and Travel](Worlds-and-Travel). The character named in ClientConnected picks the
  world; SetUserToken must then come from the account that owns that character, otherwise the
  server sends QuitGame before the player is initialised.
