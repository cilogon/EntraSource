# Cookbook: checking Entra, the plugin's tables, and the sync job by hand

This page is for CILogon staff who run the Registry and administer the Missouri CO. It
gives copyable commands for the hands-on checks the [Troubleshooting](troubleshooting.md)
checklists ask for: what Microsoft Graph says about a user or group right now, what the
plugin has stored, and how to run the sync job by hand.

The Graph recipes use the same requests the plugin makes (see
[Graph calls](entra-contract.md#graph-calls)) plus a few read-only lookups that the
plugin's permissions also allow. The SQL recipes only read. The sync-job recipes
**change** the Registry; they are marked as such.

Hostnames, CO and source ids, and where each environment's database and job shell are
reached are not in this public repository. They are in the private ITRSS operations page
(`ITRSS-Operations.md` in
[cilogon/itrss-policies](https://github.com/cilogon/itrss-policies/blob/main/ITRSS-Operations.md)),
which is open to ITRSS and CILogon staff.

- [Before you start](#before-you-start)
- [Get a token](#get-a-token)
- [Check which permissions the token carries](#check-which-permissions-the-token-carries)
- [Look up a user](#look-up-a-user)
- [Look up a group](#look-up-a-group)
- [List the source groups and their gidNumbers](#list-the-source-groups-and-their-gidnumbers)
- [List a group's members](#list-a-groups-members)
- [List a user's groups](#list-a-users-groups)
- [Is this object id a user or a group?](#is-this-object-id-a-user-or-a-group)
- [Follow paging](#follow-paging)
- [Read what the plugin has stored](#read-what-the-plugin-has-stored)
- [Run the sync job by hand](#run-the-sync-job-by-hand)

## Before you start

- **Where to run these.** Run the Graph recipes on a host where you are the only user,
  such as the Registry host or container, rather than on a shared login node. Run the SQL
  recipes against the Registry database. Run the sync job from the Registry's `app`
  directory. The ITRSS operations page says where each of these is for TEST and PROD.
- **Tools.** `curl`, `jq`, and `base64`.
- **Credentials.** The Graph recipes authenticate as the same Entra application the
  plugin uses. Its tenant id, client id, and client secret are on the Registry's OAuth2
  Server record that the EntraSource uses as its "Access Token Server"
  ([OAuth2 Server](configuration.md#oauth2-server-for-access-token-server)). Load them
  into shell variables with `read`, so the values do not appear on screen or in your
  shell history:

  ```bash
  read -r  -p 'Tenant id: '     TENANT
  read -r  -p 'Client id: '     CLIENT_ID
  read -rs -p 'Client secret: ' CLIENT_SECRET; echo
  ```

  Do not paste any of these values, or a token, into a ticket, chat, or web page.
- **When you are done**, clear them:

  ```bash
  unset TENANT CLIENT_ID CLIENT_SECRET TOKEN
  ```

A token is valid for about an hour. If a recipe starts returning HTTP 401, get a new
token.

## Get a token

This is the same client credentials request the plugin makes through the Registry
([Authentication](entra-contract.md#authentication)). The secret is sent on standard
input, not on the command line, so it does not show up in the process list.
`--data-urlencode 'client_secret@-'` reads it from standard input and URL-encodes it.

```bash
TOKEN=$(
  printf '%s' "$CLIENT_SECRET" |
  curl --silent --show-error \
    --data-urlencode "client_id=${CLIENT_ID}" \
    --data-urlencode 'scope=https://graph.microsoft.com/.default' \
    --data-urlencode 'grant_type=client_credentials' \
    --data-urlencode 'client_secret@-' \
    "https://login.microsoftonline.com/${TENANT}/oauth2/v2.0/token" |
  jq -r '.access_token'
)
[ -n "$TOKEN" ] && [ "$TOKEN" != null ] && echo 'Token obtained' || echo 'No token'
```

If there is no token, run the request again without `jq` to see the error. An
`invalid_client` error means the client id or secret is wrong or the secret has expired:
compare with the OAuth2 Server record, and see
[Authentication](entra-contract.md#authentication) for what the plugin does in that case.

The recipes below pass the token to `curl` in a header read from standard input, again
to keep it off the command line. Define this helper once per shell:

```bash
graph() {
  printf 'Authorization: Bearer %s\n' "$TOKEN" |
  curl --silent --show-error --get --header @- "$@"
}
```

Extra arguments go to `curl`, so `graph --data-urlencode '$select=id' <url>` works.

## Check which permissions the token carries

An app-only token lists the application permissions granted to the app in its `roles`
claim. Decode it on the host; do not paste a live token into a web-based JWT decoder.

```bash
printf '%s' "$TOKEN" | cut -d. -f2 | tr '_-' '/+' |
  awk '{ while (length($0) % 4) $0 = $0 "="; print }' |
  base64 -d | jq '{roles, app_displayname, exp}'
```

Compare `roles` with [Permissions for each call](entra-contract.md#permissions-for-each-call).
`exp` is the expiry time in seconds since the epoch (`date -d @<exp>` shows it).

## Look up a user

By user principal name or object id (the same request as
[call 4](entra-contract.md#graph-calls)):

```bash
graph --data-urlencode '$select=id,givenName,surname,mail,userPrincipalName' \
  'https://graph.microsoft.com/v1.0/users/<upn-or-object-id>' | jq
```

To see the extension properties the Registry maps to Identifiers, add each configured
property name to `$select`. The names are configured per EntraSource; read them with
[the extension properties query](#extension-properties) or on the source's Schema
Extension Properties page ([Schema Extension Properties](configuration.md#schema-extension-properties)).

```bash
graph --data-urlencode '$select=id,mail,userPrincipalName,<user-extension-property>,<user-extension-property>' \
  'https://graph.microsoft.com/v1.0/users/<upn-or-object-id>' | jq
```

A property with no value for the user is left out of the response. That user gets no
Identifier for it
([How a property becomes an Identifier](configuration.md#how-a-property-becomes-an-identifier)).

By email address, the way the plugin's search does it
([call 5](entra-contract.md#graph-calls)); this one needs the `ConsistencyLevel` header:

```bash
printf 'Authorization: Bearer %s\nConsistencyLevel: eventual\n' "$TOKEN" |
curl --silent --show-error --get --header @- \
  --data-urlencode "\$filter=mail eq '<address>'" \
  --data-urlencode '$select=id,mail,userPrincipalName' \
  'https://graph.microsoft.com/v1.0/users' | jq
```

A `Request_ResourceNotFound` error for an object id means there is no user with that id.
The object may have been deleted, or it may be a group; see
[Is this object id a user or a group?](#is-this-object-id-a-user-or-a-group)

## Look up a group

Source groups are matched by `mailNickname`
([mailNickname is the group's name and identity](entra-contract.md#mailnickname-is-the-groups-name-and-identity)),
which is also the CO Group's name. To find a group's object id from its name:

```bash
graph --data-urlencode "\$filter=mailNickname eq 'rss-<name>'" \
  --data-urlencode '$select=id,mailNickname,displayName' \
  'https://graph.microsoft.com/v1.0/groups' | jq
```

An empty `value` list means no group has that mailNickname.

## List the source groups and their gidNumbers

The same request as [call 1](entra-contract.md#graph-calls). Use the source group filter
configured on the EntraSource ([Entra group filter query parameter](configuration.md#entra-group-filter-query-parameter))
and the group gidNumber extension named under
[gidNumber extension property name](assumptions-and-gaps.md#gidnumber-extension-property-name).

```bash
graph --data-urlencode "\$filter=startswith(mailNickname, 'rss-')" \
  --data-urlencode '$select=id,mailNickname,extension_c5a01f20b34f469fad2518bfb66e7107_gidNumber' \
  --data-urlencode '$top=999' \
  'https://graph.microsoft.com/v1.0/groups' | jq
```

Replace the filter if the EntraSource uses a different one. A group missing the
gidNumber key in the response has no gidNumber in Entra; its CO Group gets no
`gidnumber` Identifier.

## List a group's members

Every user who is a direct or nested member, the same request as
[call 2](entra-contract.md#graph-calls). This is what the plugin stores for the group at
the next full inventory.

```bash
graph --data-urlencode '$select=id,userPrincipalName,mail' \
  --data-urlencode '$top=999' \
  'https://graph.microsoft.com/v1.0/groups/<group-object-id>/transitiveMembers/microsoft.graph.user' | jq
```

To check one user, filter the result with `jq`, for example
`| jq '.value[] | select(.id == "<user-object-id>")'`, and follow paging if the group has
more than 999 members.

## List a user's groups

Every group the user is in, directly or through nesting. Filter to the source groups by
name:

```bash
graph --data-urlencode '$select=id,mailNickname' \
  --data-urlencode '$top=999' \
  'https://graph.microsoft.com/v1.0/users/<user-object-id>/transitiveMemberOf/microsoft.graph.group' |
  jq '.value[] | select(.mailNickname != null and (.mailNickname | startswith("rss-")))'
```

If every `mailNickname` comes back `null`, the app's permissions return only ids for
these groups ([Permissions for each call](entra-contract.md#permissions-for-each-call));
look each id up as shown in
[Is this object id a user or a group?](#is-this-object-id-a-user-or-a-group) instead.

This answers "should the user be in group Y?" from Entra's side. What the Registry shows
depends on the last full inventory, not on this answer
([Timing](troubleshooting.md#before-you-start)).

## Is this object id a user or a group?

A log line or a stored record may carry an object id with no context. Ask for it as a
user, then as a group:

```bash
graph 'https://graph.microsoft.com/v1.0/users/<object-id>?$select=id,userPrincipalName,mail' | jq
graph 'https://graph.microsoft.com/v1.0/groups/<object-id>?$select=id,mailNickname,displayName' | jq
```

Whichever request returns the object tells you its kind; the other returns
`Request_ResourceNotFound`. If both do, no object has that id: it was deleted, or the id
is wrong. (These two requests stay within the plugin's user and group permissions; the
generic `directoryObjects/<object-id>` request may need a broader permission.) For a group, `groups/<object-id>/transitiveMemberOf` shows which groups it is
nested in, which explains how its members reach a source group.

## Follow paging

Graph returns at most `$top` items per response. When there are more, the response has
an `@odata.nextLink`; request that URL as-is to get the next page, until a response has
no `@odata.nextLink`. The plugin does the same
([Graph calls](entra-contract.md#graph-calls)).

```bash
url='https://graph.microsoft.com/v1.0/groups/<group-object-id>/transitiveMembers/microsoft.graph.user?$select=id&$top=999'
while [ -n "$url" ]; do
  page=$(graph "$url")
  printf '%s' "$page" | jq -r '.value[].id'
  url=$(printf '%s' "$page" | jq -r '."@odata.nextLink" // empty')
done
```

## Read what the plugin has stored

The plugin keeps its own tables (see [Data model](developer-guide.md#data-model)). These
queries read them. The table names carry the Registry's prefix, `cm_` by default. Find
the EntraSource's id first:

```sql
SELECT es.id AS entra_source_id, ois.id AS ois_id, ois.description,
       es.source_group_filter, es.max_inventory_cache, es.inventory_cache_start
FROM cm_entra_sources es
JOIN cm_org_identity_sources ois ON ois.id = es.org_identity_source_id;
```

### When the last full inventory started

`inventory_cache_start` in the query above. Add `max_inventory_cache` minutes to it: no
Entra change made after the start time reaches the Registry before then
([How to find when the last full inventory started](troubleshooting.md#how-to-find-when-the-last-full-inventory-started)).

### Stored source groups

```sql
SELECT id, mail_nickname, graph_id, gidnumber, modified
FROM cm_entra_source_groups
WHERE entra_source_id = <entra-source-id>
ORDER BY mail_nickname;
```

A group listed in Entra (see [the source group list](#list-the-source-groups-and-their-gidnumbers))
but missing here has not been seen by a full inventory yet. A `gidnumber` that differs
from Entra is expected once stored
([A stored gidNumber is never refreshed from Entra](assumptions-and-gaps.md#a-stored-gidnumber-is-never-refreshed-from-entra)).

### A user's stored record and memberships

The plugin stores only the user's object id; the user's attributes are read from Graph at
each retrieve. Start from the Entra object id (from [Look up a user](#look-up-a-user)):

```sql
SELECT r.id AS record_id, g.mail_nickname, m.modified AS membership_modified
FROM cm_entra_source_records r
LEFT JOIN cm_entra_source_group_memberships m ON m.entra_source_record_id = r.id
LEFT JOIN cm_entra_source_groups g ON g.id = m.entra_source_group_id
WHERE r.entra_source_id = <entra-source-id>
  AND r.graph_id = '<user-object-id>'
ORDER BY g.mail_nickname;
```

- No rows: the user is not in the plugin's inventory.
- A record with no memberships, or without group Y: the last full inventory did not
  record that membership. These mailNicknames are what `retrieve()` puts in the user's
  `memberOf` ([Retrieve](how-sync-works.md#retrieve)).

### Extension properties

The user extension properties configured for the EntraSource, and the Identifier type
each one becomes:

```sql
SELECT property, identifier_type
FROM cm_entra_source_extension_properties
WHERE entra_source_id = <entra-source-id>;
```

These are managed in the Registry UI; see
[Schema Extension Properties](configuration.md#schema-extension-properties).

## Run the sync job by hand

**These commands change the Registry.** A sync creates or updates Org Identities, runs
the source's Pipeline (which can create or update CO People, cluster accounts, and group
memberships), and can trigger provisioning to LDAP and DynamoDB. A sync of a whole source
can also start a full inventory. Try a command on TEST before running it on PROD.

Run from the Registry's `app` directory, as the user the Registry runs as. `-s` runs the
job in the foreground (synchronously) instead of queuing it.

All of the source's records:

```bash
./Console/cake job CoreJob.Sync -s --coid <co-id> --ois_id <ois-id> 2>&1 | tee /tmp/sync.out
```

One record, by the user's Entra object id (the source key):

```bash
./Console/cake job CoreJob.Sync -s --coid <co-id> --ois_id <ois-id> --source_key <user-object-id>
```

The Sync job takes four parameters (`SyncJob::parameterFormat()` in the Registry's
CoreJob plugin):

| Parameter | Meaning |
| --------- | ------- |
| `ois_id` | The Organizational Identity Source to process; all sources by default. |
| `source_key` | One record's source key (for this plugin, the Entra object id); requires `ois_id`. |
| `force` | Force processing, even of records that look unchanged. |
| `reference_id` | Match a Reference Identifier; requires `source_key`. These recipes do not use it. |

For one record the job creates the Org Identity, or syncs it if it already exists.

**How long it takes (as of January 2025).** A full sync of the EntraSource took about 22
minutes: about 15 minutes to refresh about 3,000 user records and about 7 minutes for
about 770 source groups and their memberships. The numbers have grown since, so expect
longer.

The job's progress and errors are in the CO's Jobs list and in the Registry error log
([Before you start](troubleshooting.md#before-you-start)).
