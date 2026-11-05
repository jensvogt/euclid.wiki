# EAM: Identity

EAM decides who a caller is and what they may do. It holds the access hierarchy (accounts and the namespaces under
them), the users and user groups, the roles and the grants that give roles to people, and the access keys that
applications and the CLI sign requests with. It also issues sessions, either for a euclid password or for a sign-in at an
OpenID Connect or SAML 2.0 identity provider.

You use it on day one to change the bootstrap password, and afterwards whenever someone needs access to something.
Every module checks each request against the roles and grants that EAM stores.

**Familiar as:** IAM. **Binary:** `euclid-eam`.

## Concepts

### Accounts and namespaces

- An **account** is the top level of the hierarchy. It is named by its account ID, for example `000000000000`. Only an
  installation administrator can create or delete one.
- A **namespace** sits under an account, for example `development`, `integration` or `production`. Names only need to be
  unique within their account.
- Your session has at most one **active namespace**. It is sent as the `x-euclid-namespace` header on every later
  command, in every module. There is no per-command override: you switch it with `change-namespace` or at login.
- On startup EAM creates the first account in `euclid.account-ids` and the namespaces in `euclid.namespaces` if they do
  not exist yet.

### Users, groups and administrators

- A **user** has a user ID, an email address, an account and a region. Its ERN is
  `ern:eam:<region>:<account>:user:<userId>`.
- A **user group** is installation-wide, not per account. Its ERN is `ern:eam:<region>:<account>:userGroup:<name>`.
  Groups are flat: a group is never a member of another group.
- There is no "is admin" flag. There are two levels instead:
  - **Installation administrator**: membership in the user group named `administrator`. Such a user may manage every
    user, group, account and namespace, passes every role check without holding a grant, and is the only kind of caller
    that can reach `emm`.
  - **Account administrator**: a grant of the built-in `account-administrator` role in one account. It lets you manage
    that account's namespaces. It does not cover the role commands (see Notes).
- An application deployed by EAP runs as its own technical user, `app-<applicationId>`. Look it up with
  `eam get-user -u app-<applicationId>`.

### Roles, permissions and grants

- Access is **deny by default**. What a user may do is the union of their own grants and the grants of every group they
  are in. There are no deny rules and no role hierarchy.
- A **permission** is `<module>:<action>`, the same pair a request carries in `x-euclid-target` and `x-euclid-action`,
  for example `ens:publish-message`. The list is generated from what the modules actually dispatch. Two wildcards exist:
  `<module>:*` and `*:*`.
- A **role** is a named set of permissions in one account. It says what may be done, never by whom or where.
- A **grant** gives one role to one principal (a user ERN or a user-group ERN), scoped to namespaces of one account and to
  ERN patterns for actions that name a resource. A pattern is exact or ends in `*`. A grant's scope cannot be edited:
  revoke it and grant again. The role is looked up when the grant is evaluated, so changing a role changes every grant of
  it at once.
- Seven **built-in roles** exist in every account and cannot be edited or deleted:

| Role | What it allows |
|---|---|
| `account-administrator` | `*:*` within the account. Does not reach `emm` or `emd`. |
| `operator` | Every action except the destructive ones and access management. |
| `reader` | Every action that only reads. |
| `publisher` | Send to a queue, publish to a topic, and resolve both by name. |
| `consumer` | Take messages off a queue and manage a topic subscription. |
| `application` | What EAP gives a deployed application: publish, consume, read and write objects, and manage its own delivery queue. Always granted with an explicit resource list. |
| `transfer` | Everything an FTP or SFTP client can do on a transfer server, plus the four ESM object actions those turn into. |

`account-administrator`, `operator` and `reader` are computed from the permission list by rule, so an action a module
gains appears in them on the next build.

### Sessions and access keys

- `eam login` returns a signed JWT bearer token, valid for one hour. The CLI saves it in `$HOME/.euclid/credentials`
  (directory mode 0700, file mode 0600). If the server answers 401, the CLI deletes that file and you log in again.
- An **access key** is a separate credential for signing requests (RFC 9421 by default, or SigV4). Its secret is shown
  only once, when you create it.
- Changing a password or renaming a user does not end existing sessions. The token stays valid until it expires.

## Common tasks

### Log in and change the bootstrap password

A fresh installation has a user `admin` with password `admin`. Change it straight away. A password you leave off the
command line is asked for at the terminal without echo.

```bash
euclid-cli eam login --user admin --password admin
euclid-cli eam change-password            # asks for the old password and the new one twice
```

### Create a user and make them an administrator

`register` needs the region, account, user ID, email and password. Group membership commands take ERNs, not bare names.

```bash
euclid-cli eam register --region eu-central-1 --account-id 000000000000 \
    --user jdoe --email jdoe@example.com --password 'change-me'

euclid-cli eam user-group-add-user \
    --user-group ern:eam:eu-central-1:000000000000:userGroup:administrator \
    --user ern:eam:eu-central-1:000000000000:user:jdoe
```

### Set up an account with a namespace

```bash
euclid-cli eam create-account --account-id 123456789012 --name "Payments Team"
euclid-cli eam create-namespace --account-id 123456789012 --name development
euclid-cli eam list-namespaces --account 123456789012
```

### Grant a role and check that it works

`check-permission` evaluates the same rules a real request would, including group membership, and tells you what
decided the answer.

```bash
euclid-cli eam grant-role --role operator \
    --principal ern:eam:eu-central-1:123456789012:user:jdoe \
    --account 123456789012 --namespace development

euclid-cli eam check-permission --user jdoe --target ens --action publish-message \
    --namespace development
```

To take a grant away, find its ID and revoke it:

```bash
euclid-cli eam list-grants --principal ern:eam:eu-central-1:123456789012:user:jdoe
euclid-cli eam revoke-role --grant-id <grantId>
```

### Write a role of your own

Check `list-roles` first; a built-in role may already say what you need. `update-role` replaces the whole permission
list, so start from what `get-role` prints.

```bash
euclid-cli eam list-permissions
euclid-cli eam create-role --name topic-publisher \
    --permission ens:publish-message ens:list-topics \
    --description "May publish to topics, and see which exist"

euclid-cli eam grant-role --role topic-publisher \
    --principal ern:eam:eu-central-1:000000000000:userGroup:developers \
    --namespace production \
    --resource 'ern:ens:eu-central-1:000000000000:production:topic:order-*'
```

### Work in a namespace, and sign with an access key

```bash
euclid-cli eam login --user jdoe --namespace development
euclid-cli eam change-namespace --namespace production
euclid-cli eam change-namespace --namespace ""      # back to unscoped

euclid-cli eam create-access-key                    # the secret is printed once
euclid-cli eam list-access-keys
euclid-cli eam delete-access-key --accessKeyId <accessKeyId>
```

### Sign in through an identity provider

With `oidc` or `saml` enabled in the configuration, the CLI opens a browser and catches the result on a loopback port.
`--onelogin` signs in through OneLogin's API instead, for logins that must run without a browser.

```bash
euclid-cli eam login --oidc
euclid-cli eam login --saml
euclid-cli eam login --onelogin --application prod
```

## Command reference

| Command | Purpose |
|---|---|
| `login` | Sign in with a password, `--oidc`, `--saml` or `--onelogin`, and store the session token. |
| `register` | Create a user. Administrators only. |
| `list-users` | List users, filtered by user ID prefix, paged and sorted. |
| `get-user` | Show one user: account, region, login ability, access keys. |
| `delete-user` | Delete a user. |
| `change-password` | Change your own password, or reset another user's as an administrator. |
| `change-userid` | Rename a user, moving their ERN, grants and group memberships. |
| `create-access-key` | Create an access key for yourself and store it locally. |
| `list-access-keys` | List your own access keys (never their secrets). |
| `delete-access-key` | Delete one of your own access keys. |
| `create-user-group` | Create an empty user group. |
| `list-user-groups` | List user groups with their members. |
| `get-user-group` | Show one user group and who is in it, by name or ERN. |
| `user-group-add-user` | Add a user to a group (both by ERN). |
| `user-group-remove-user` | Remove a user from a group (both by ERN). |
| `delete-user-group` | Delete a user group. |
| `create-account` | Create an account. Installation administrators only. |
| `list-accounts` | List accounts. Installation administrators only. |
| `get-account` | Show one account by ID or ERN. |
| `delete-account` | Delete an account that has no namespaces or grants left. |
| `create-namespace` | Create a namespace under an account. |
| `list-namespaces` | List the namespaces of an account. |
| `delete-namespace` | Delete a namespace that no grant references. |
| `change-namespace` | Switch or clear the active namespace of your session. |
| `create-role` | Create a role in your account. |
| `update-role` | Replace a role's permissions, for every grant of it at once. |
| `get-role` | Show one role and its permissions. |
| `list-roles` | List the built-in roles and your account's own. |
| `delete-role` | Delete a role that no grant names. |
| `grant-role` | Give a role to a user or group, scoped to namespaces and resources. |
| `revoke-role` | Remove one grant by its ID. |
| `list-grants` | List grants by principal, by role, or for a whole account. |
| `check-permission` | Ask whether a user may do something, and why. |
| `list-permissions` | List every permission a role can hold. Any logged-in user. |

## Configuration

Keys under `euclid.modules.eam`, as shipped in `dist/linux/etc/euclid.json` and `dist/docker/etc/euclid.json`.

| Key | Shipped value | Purpose |
|---|---|---|
| `active` | `true` | Whether the manager starts the module. |
| `dependencies` | `["emd"]` | Modules that must be up first. `emd` only matters when it is the database backend. |
| `socketPath` | `/var/run/euclid/euclid-eam.sock` | Unix socket the module listens on. |
| `executable` | `/usr/local/euclid/bin/euclid-eam` | Binary the manager starts. |
| `minInstances` / `maxInstances` | `1` / `2` | Size of the process pool. |
| `threads` | `2` (Linux), `8` (Docker) | Worker threads per instance. |
| `jwt-secret` | `changeme-set-a-real-secret-in-production` | HS256 secret that session tokens are signed with. Must be at least 32 bytes. Generate one with `openssl rand -hex 32`. |
| `oidc.enabled` | `false` | Offer sign-in through an OpenID Connect provider. |
| `oidc.issuer` | placeholder | Provider issuer URL. Endpoints are discovered from it. |
| `oidc.client-id` / `oidc.client-secret` | empty | Credentials of the euclid client at the provider. |
| `oidc.redirect-uri` | `https://localhost:5566/eam/oidc/callback` | Browser redirect URI registered with the provider. |
| `oidc.scopes` | `openid profile email` | Scopes requested. |
| `oidc.username-claim` / `oidc.email-claim` | `preferred_username` / `email` | Claims that give the user ID and email. |
| `oidc.jit-provisioning` | `true` | Create a user on first sign-in, with no grants. |
| `oidc.link-existing-users` | `false` | Let a federated sign-in adopt an existing euclid user of the same name. |
| `oidc.return-to-prefixes` | not shipped | URLs outside the gateway that a browser sign-in may return to. |
| `saml.enabled` | `false` | Offer sign-in through a SAML 2.0 identity provider. |
| `saml.entity-id` / `saml.acs-url` | `https://localhost:5566/eam/saml/metadata` / `.../eam/saml/acs` | euclid's own SAML identity and assertion consumer service. |
| `saml.idp-entity-id` / `saml.idp-sso-url` | empty | The provider's identity and sign-in URL. |
| `saml.idp-certificate-file` | `/usr/local/euclid/etc/saml-idp.crt` | The provider's signing certificate. Required. |
| `saml.username-attribute` / `saml.email-attribute` | empty / `email` | Attributes that give the user ID and email. |
| `saml.jit-provisioning` / `saml.link-existing-users` | `true` / `false` | Same meaning as for OIDC. |
| `saml.allow-idp-initiated` | `false` | Accept assertions euclid did not request. Needed for `login --onelogin`. |

Related top-level keys: `euclid.region`, `euclid.account-ids` and `euclid.namespaces` seed the bootstrap account and
namespaces. `euclid.authorization.mode` may only be `enforce` or absent. For the CLI side of `--onelogin`, see
`euclid.cli.onelogin` in the README.

## Notes and limitations

- **The bootstrap `admin` comes back.** On every start EAM creates a user `admin` with password `admin` if no user of
  that ID exists, and grants it `account-administrator` in the first configured account. Deleting or renaming `admin`
  therefore does not get rid of it. Change its password instead.
- **Change `jwt-secret`.** EAM refuses to start without a configured secret or with one shorter than 32 bytes. The
  shipped placeholder is long enough to pass that check, so nothing stops you running with it. Anyone who knows the
  secret can mint tokens.
- **Keep two administrators.** Removing the last member of the `administrator` group, or deleting the group, leaves
  nobody who can administer the installation.
- **Account administrators cannot manage roles.** Every role command except `list-permissions` needs an installation
  administrator, so an account administrator cannot grant roles even in their own account.
- **`list-grants --principal` understates rights.** It shows only that principal's own grants, not those it holds
  through groups. Use `check-permission` for the full answer. `check-permission` always says yes for an installation
  administrator.
- **`revoke-role` with an unknown ID succeeds.** Check the result with `list-grants`, not with the exit status.
- **`emm` and `emd` cannot be granted.** No permission exists for them, including through `*:*`.
- Users created from an identity provider, and application principals, have no password. `change-password` refuses them
  with HTTP 409.
- `change-userid` refuses a rename while an EAP application runs as that user. Audit records and the recorded owners of
  buckets and queues keep the old name.
- Federated users are matched on the provider's `sub` claim (OIDC) or NameID (SAML), not on name or email. SAML
  assertions must be signed and unencrypted, and each one is accepted only once.

## See also

- [Home](Home)
- [Role concept](https://github.com/jensvogt/euclid/blob/main/docs/role-concept.md)
- [EAP: Applications](EAP-Applications) (application principals), [ETS: Transfer](ETS-Transfer) (the `transfer` role),
  [EAD: Audit](EAD-Audit), [EMM: Module Management](EMM-Module-Management)
- Man page: https://github.com/jensvogt/euclid/blob/main/cli/docs/man/euclid-cli-eam.1
