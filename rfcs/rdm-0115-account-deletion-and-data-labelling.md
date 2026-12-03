- Start Date: 2026-11-27
- RFC PR: [#<PR>](https://github.com/inveniosoftware/rfcs/pull/<PR>)
- Authors: Victor Ciurana
- ~20 min read

# Account deletion, personal data export and personal data labelling (**WIP**)

## Summary

This RFC proposes 4 main things that go hand in hand:
1. The ability for a user to delete their own account from the account settings page.
2. The ability for a user to download all of their personal data.
3. The ability for an admin to delete a user from the admin page.
4. The labelling of all personal user data throughout all of invenio.

The labels are what make 1 and 2 possible: the code that deletes a user's data is generated from them, so nobody has to keep a deletion script up to date.

## Motivation

* From the user perspective:
    * I want to delete my account.
    * I want all my personal data to be removed.
    * I don't want to have to contact support or the project admin to ask them to delete my account.
    * I want to download all my personal data.
* From the admin perspective:
    * I want to be able to delete a user from the admin page.
    * I want to be able to delete a user and I'm not a technical person.
    * I want to be able to delete a user but I don't have terminal access to run the command.
* From the legal perspective:
    * I want to comply with GDPR and similar laws.
* From the developer perspective:
    * I want to add new features but I don't want to update a delete script every time I'm adding new data related to a user.

## Detailed design

### How it works, in short

1. **Label.** Every table says what happens to a user's rows. In tables linked to a user, each column says whether it is personal data. The labels sit next to the columns, in SQLAlchemy's `info` dict.
2. **Check.** When the app starts, `invenio-accounts` follows the foreign keys from `accounts_user` and finds every table linked to a user. A missing label is reported, so a developer can't forget one.
3. **Generate.** From the labels, the app builds the DELETE and UPDATE statements that remove one user's data. Nobody writes them by hand.
4. **Run.** When a user or an admin confirms, a background task runs those statements in one transaction. Then it rebuilds the user's search documents and cleans the audit logs.

### Words used in this RFC

| Word | Meaning |
|---|---|
| Personal data | Any information relating to an identified or identifiable natural person. ([GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02016R0679-20160504#art_4.tit_1)) |
| FK | Foreign key. A column that points to a row of another table, for example `user_id` pointing to `accounts_user.id`. |
| Policy | What happens to a table's rows when their user is deleted: `none`, `anonymize` or `delete`. Set once per table. |
| Label | What happens to one column: `ref`, `scrub` or `keep`. |
| Anonymize | Keep the row, but empty its personal columns. |
| Scrub | Set a column to NULL. |
| Tombstone | What Invenio already does when an admin removes a record: the record page is replaced by a short "removed" page, and the DOI keeps working. |
| Blocker | A rule that stops a deletion for now, for example "this user is the only owner of a community". |
| PoC | The proof of concept repository that runs the code in this RFC: [ciurana-life/user-deletion-poc](https://github.com/ciurana-life/user-deletion-poc/tree/opensearch). |

### What the user and the admin see

On the user side we have 2 new sections on his profile, one for downloading personal data and a "danger zone":
![](0115/download-data-3-profile.png)

Clicking "Delete account" shows a summary of the data that will be deleted, and a button to allow the user the download of all his personal data:
![](0115/download-data-1-deletion-summary.png)

If the user can't delete their account right now, we tell them why. There are 2 checks (blockers) before deleting:
1. They own no published records that are older than 30 days.
2. They are not the only owner of a community.

![](0115/03-deletion-blocked.png)

Records younger than 30 days don't block the deletion and don't need to be transferred to another user. They are tombstoned, like a record an admin removes. The 30 days can be changed with `RDM_USER_DELETION_RECORD_AGE_DAYS`.

If they are able to delete their account, they get an email with a link to the following page. It reminds them of the data that will be deleted and has a final button to confirm, they are also asked if they want to download a copy of their data before deleting the account:
![](0115/download-data-2-final-confirmation.png)

Once deleted, the comments from the user appear as follows:
![](0115/05-deleted-user.png)

The admin page also gets a button to delete users:
![](0115/06-admin-delete-action.png)

The admin also gets a summary of the data before the final deletion:
![](0115/07-admin-delete-summary.png)

### Endpoints (sketch, names open):

```
GET   /api/users/me/deletion          → summary: what will be deleted, what stays,
                                        which records are tombstoned, blockers
POST  /api/users/me/deletion          → request deletion, sends the email
GET   /account/delete/<token>         → final "Delete" page
POST  /api/users/me/deletion/confirm  → runs the deletion as a background task
GET   /api/users/me/personal-data     → runs a background task that collects all the personal data and sends an email with a zip that contains all the data.
```

### What is deleted and what stays

| Data | What happens |
|---|---|
| The account row (`accounts_user`) | Kept, with email, username, name and affiliations emptied. Other rows still point to it, so it can't go. |
| Login history, sessions (database and Redis), linked accounts (ORCID, GitHub...), tokens | Deleted. |
| Comments and request history | Kept. Shown as "Deleted user". |
| Published records younger than 30 days | Tombstoned. |
| Published records older than 30 days | Block the deletion until they are dealt with. |
| Unpublished drafts | Deleted. |
| Community memberships | Removed. The user leaves each community. If they are the only owner, the deletion is blocked. |
| Audit logs | Kept. Email, username, IP and session are removed. The user id stays. |
| Search documents | Rebuilt or deleted, so they match the database. |
| Job logs | Deleted by the existing retention (`JOBS_LOGGING_RETENTION_DAYS`, 90 days). |
| Statistics | Nothing to do. They are anonymized before they are stored. |
| Server logs and backups | Outside the application. Each instance's own retention applies. |

### Labelling personal data

#### Tables: the policy

**Every table** declares a policy:

| Policy | Meaning |
|---|---|
| `none` | No personal data and no link to a user. |
| `anonymize` | The user's rows stay. Personal columns are emptied. |
| `delete` | The user's rows are removed. |

```python
__table_args__ = {"info": {"user_data": "anonymize"}}
```

#### Columns: the label

**In `anonymize` and `delete` tables, every column** has a label:

| Label | Meaning |
|---|---|
| `ref` | Points at the user. Used to find the user's rows. |
| `scrub` | Personal data. Set to NULL. |
| `keep` | Not personal. Left as it is. |

```python
last_login_ip = db.Column(db.String(64), info={"user_data": "scrub"})
```

> The `info` value is a dictionary that SQLAlchemy gives every table and column. It is not part of the database, so labelling needs no migration.

Most columns need no label:
- Foreign keys to `accounts_user.id`, or to a table that leads to it, count as `ref`.
- `id`, `created`, `updated` and `version_id` count as `keep`.

#### Copies without a foreign key

Sometimes a table copies a user value instead of pointing at the user, for example `accounts_domains.domain`. The column then says where the value comes from, so the deletion can find the rows by value:

```python
email = db.Column(
    db.String,
    info={"user_data": "scrub", "copy_of": "accounts_user.email"},
)
```

#### JSON

Keys inside JSON columns are labelled on the schema that writes them: the marshmallow field `metadata`, or a keyword in the JSONSchema. Open fields (`Dict`, `Raw`, JSON without a schema) get one label for the whole value, never labels inside it.

*Edge case to consider*: guest user requests without `clean-access-request-tokens` set.

### How the labels are checked

The current relationships to the user in Postgres look like this:
![](0115/user-fk-graph.png)

The check is designed to stop new FK data from being added to this graph without labels, for example:

![](0115/user-fk-graph-examples.png)

At startup, SQLAlchemy fires the `after_configured` event once all models are loaded. `invenio-accounts` listens to it, finds every table linked to the user and checks their labels:

```python
def classify(column, user_linked_tables):
    """Return the label of a column, or None if it has none."""
    if "user_data" in column.info:
        return column.info["user_data"]   # labelled by the developer
    if parents(column) & user_linked_tables:
        return "ref"                       # a FK that leads to the user
    return DEFAULTS.get(column.key)       # id, created, updated, version_id


@event.listens_for(Mapper, "after_configured")
def check_user_data():
    """Report every table or column linked to the user that has no label."""
    user_linked_tables = find_user_linked_tables(db.metadata)
    errors = check_all_user_data(db.metadata, user_linked_tables)
    if errors:
        raise TypeError("Unclassified user data:\n " + "\n ".join(errors))
```

The full code is in [Appendix A](#Appendix-A-PoC-code) and in the PoC ([`prevention.py`](https://github.com/ciurana-life/user-deletion-poc/blob/opensearch/poc/user_data/prevention.py), [`events.py`](https://github.com/ciurana-life/user-deletion-poc/blob/opensearch/poc/user_data/events.py)).

A developer who adds a column and forgets the label sees this when they run the code locally or run the tests:

```
TypeError: Unclassified user data.
    in_person_event_user.email: missing info= tag.
    ---
    Unsure of what this error means?
    please check out the docs at ...
```

The PoC only checks tables linked to the user. The real check also requires a policy on every other table, `none` included (see [Checks](#Checks), problem 1).

### How the deletion is generated

The same startup event builds the SQL that deletes one user's data. It walks the tables children first, so foreign keys never block a DELETE, and binds the user id as a parameter. For the `invenio-accounts` tables it gives something like:

```sql
DELETE FROM accounts_user_session_activity WHERE user_id = :target_user_id;
DELETE FROM accounts_user_login_information WHERE user_id = :target_user_id;
UPDATE accounts_user
   SET email = NULL, username = NULL, displayname = NULL, profile = NULL, ...
 WHERE id = :target_user_id;
```

A table with no direct FK to the user is reached through its parents:

```sql
DELETE FROM thumbnail
 WHERE thumbnail.post IN (SELECT posts.id FROM posts WHERE posts.user_id = :target_user_id);
```

Data the foreign keys can't see, like the audit logs, adds its own statement with `register_external_delete()`. Everything runs in one transaction.

The full code is in [Appendix A](#Appendix-A-PoC-code) and in the PoC ([`policy.py`](https://github.com/ciurana-life/user-deletion-poc/blob/opensearch/poc/user_data/policy.py)).

> Downloading the user's data is not part of this RFC. With this structure it is easy to add later: the same `build_where()` gives one SELECT per table, and the rows can be written to a zip with one CSV file per table.

### OpenSearch

Most indexes are copies of Postgres rows. For example the `users` index is built from `accounts_user`, and the `communitymembers` index copies the member's email and username. Postgres is the source of truth, so these indexes need no labels. Each module only says which table an index is built from, and how to reindex a row:

```python
# invenio_users_resources/user_data.py
def register(registry):
    registry.register_index("users", table="accounts_user", reindex=reindex_users)
```

When a user is deleted:

1. Before the SQL runs, collect the ids of every row the deletion will touch. Deleted rows can't be found afterwards. The SELECTs use the same `build_where()` as the delete statements. For example: `{"accounts_user": [42], "communities_members": [7, 9]}`.
2. Run the SQL and commit.
3. For each table, find the indexes built from it, and fix their documents:

| The row after the SQL | Its document |
|---|---|
| Anonymized (still there) | Reindexed. The new document has no scrubbed data. |
| Deleted | Deleted. |

![](0115/opensearch-deletion-flow.png)


For example, the `users` document before and after:

```json
{"id": "42", "username": "alice", "email": "alice@example.org", "profile": {"full_name": "Alice Liddell"}}
```
```json
{"id": "42", "username": null, "email": null, "profile": {}}
```

Failed reindexing is retried by a Celery task.

A few indexes are written directly, with no table behind them: audit logs, job logs and stats events. They declare a policy in their mapping instead (see [Checks](#Checks), problems 2 and 3). Audit logs have their own section below.

### Audit logs

The audit logs copy the user's personal data and have no foreign key to the user, so the generated SQL can't find it. They use the same labelling idea, applied to their schemas.

There are 13 actions registered through the `invenio_audit_logs.actions` entry point (5 in `invenio-drafts-resources` and 8 in `invenio-rdm-records`). All of them hold this personal data:
* user.username
* user.email
* metadata.ip_address
* metadata.session

An example of labelling the metadata:
```python
# From invenio-drafts-resources
class BaseAuditLog(AuditLogAction):
    # ...
    metadata_schema = {
        "ip_address": fields.Str(
            required=True,
            metadata={
                "description": "IP address of the client.",
                "user_data": "scrub" # <-- NEW
            },
        ),
        "session": fields.Str(
            required=False,
            metadata={
                "description": "Session identifier.",
                "user_data": "scrub" # <-- NEW
            },
        ),
        "request_id": fields.Str(
            required=False,
            metadata={
                "description": "Unique identifier for the request.",
                "user_data": "scrub" # <-- NEW
            },
        ),
    }
```

When the app starts, `invenio-audit-logs` checks the schemas of every registered action. As with tables, a missing label fails the developer's tests.

When a user is deleted, their audit log rows are kept, but every `scrub` field is removed from them. This is one UPDATE on `audit_logs_metadata`, that `invenio-audit-logs` registers with `register_external_delete()`:

```sql
UPDATE audit_logs_metadata
SET json = json #- '{user,email}' #- '{user,username}'
                #- '{metadata,ip_address}' #- '{metadata,session}' #- '{metadata,request_id}'
WHERE user_id = :target_user_id;
```

The ids stay, because the account row stays too (anonymized). So the log still shows that user 42 created a draft, but not who user 42 was. For example:

```json
{"action": "draft.create", "user": {"id": "42", "username": "alice", "email": "alice@example.org"},
 "metadata": {"ip_address": "192.0.2.10", "session": "a1b2c3", "request_id": "f00d"},
 "resource": {"type": "record", "id": "abcd-1234"}}
```
```json
{"action": "draft.create", "user": {"id": "42"},
 "metadata": {},
 "resource": {"type": "record", "id": "abcd-1234"}}
```

The search documents of those rows are then reindexed, like the other indexes.

This only works if every audit log goes through the `AuditLog` record class of `invenio-audit-logs`, and so ends up in `audit_logs_metadata` and the `auditlog` index. If another package subclasses `AuditLog`, it could store logs in its own table or index, or with its own schema, and we would lose track of that data. The UPDATE above would never see it. To prevent this, `AuditLog` refuses subclasses defined outside `invenio-audit-logs`:

```python
# invenio_audit_logs/records/api.py
class AuditLog(Record):

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)

        defined_in_this_package = cls.__module__.startswith("invenio_audit_logs.")
        if not defined_in_this_package:
            raise TypeError(
                f"{cls.__module__}.{cls.__name__} can't subclass AuditLog. "
                "Register a new action with AuditLogAction instead."
            )
```

Other packages add their own logs by subclassing `AuditLogAction` and registering it in the `invenio_audit_logs.actions` entry point, like the 13 actions above. That path is checked for labels at startup.

> [invenio-audit-logs#31](https://github.com/inveniosoftware/invenio-audit-logs/pull/31) adds a retention for audit logs. It can be configured: `AUDIT_LOGS_RETENTION_DEFAULT` sets the months for every action (13 by default), and `AUDIT_LOGS_RETENTION` sets it per action, for example `{"user.login": 2, "user.block": KEEP_FOREVER}`. Even a short retention doesn't replace this step, because a deletion request has to be handled within weeks, and some actions can be kept forever.

### Checks

There are some scenarios where a developer might add new fields with user data and the startup check would not see them. Here they are, with a proposed solution for each.

1. **Problem**: A developer adds a new table that stores personal data without a FK to the user. They copy data from an existing table, or get a new kind of data from a form.
    - Solution: Every table has to set `__table_args__ = {"info": {"user_data": <value>}}`, `none` included. The check fails if it is missing. This makes the developer think about it once per table.

2. **Problem**: An OpenSearch index with no table behind it. The same problem as before, but in OpenSearch.
    - Solution: Every such index declares its policy in its mapping, the same way tables do with `__table_args__`: `"mappings": {"_meta": {"user_data": <value>}}`. Indexes built from a table use `register_index()` instead.

### Personal data download
The user will have 3 places where he can request all his personal data, as shown in [How the proposed changes look for the user and the admin](#how-the-proposed-changes-look-for-the-user-and-the-admin).:
1. A button in the first preview that shows what data will be deleted if he clicks on the "danger zone" delete.
2. A button in the second preview that shows what data will be deleted in the final page the user sees after clicking the email that navigates to the final confirmation page.
3. A button in his profile page under `/account/settings/profile`.

The same function that is triggered with `@event.listens_for(Mapper, "after_configured")` at app startaup will also build the download queries from all the labels in the code, instead of building DELETE staements here we build SELECT ones.

When the user clicks in one of the buttons a task will run to start building the zip file and send it once is done via email.

For data in Postgress csv files will be created, and for the OpenSearch data it will be sent as JSON.

There is no current indication that the generated zip will exceed the size limit some email clients allow.


### Who comes first?


We have 2 actions that can be triggered simultaniously and cause some consistency problems. For example, if a personal data download starts building the zip file while the delete query is ran. 

Since the personal data might be fast to download the better option might be to block the delete button while the front end waits for the response of the download, making it sync.


<details>
<summary><-- CLICK THIS ARROW - More elaborated proposal if we find that the user download can take some time to process:</summary>
To prevent this from happening a new table will be created to store the state of what action is ongoing.

Example just delete:
```mermaid
flowchart TD
    A[Delete task starts] --> B[Table: none -> deleting]
    B --> C[Delete user data]
    C --> D[Table: deleting -> deleted]
```

Example download then delete:
```mermaid
flowchart TD
    A[Download task starts] --> B[Table: none -> building_zip]
    B --> C[Building ZIP]
    C --> D[Table: building_zip -> none]

    E[Delete task starts] -->F{Table state?}
    F -- building_zip -->G[Wait 60 s]
    G --> F
    F -- none --> H[Table: none -> deleting]
    H --> I[Delete user data and ZIPs]
    I --> J[Table: deleting -> deleted]

    D -.frees the table.-> F
```
</details>

### Configuration

Every Invenio config variable can also be set from the environment, with the `INVENIO_` prefix. Values are read as Python literals, so lists work too:

```bash
INVENIO_ACCOUNTS_USER_DELETION_ENABLED=True
INVENIO_ACCOUNTS_USER_DELETION_EXCLUDED_ROLES="['administration', 'curator']"
INVENIO_RDM_USER_DELETION_RECORD_AGE_DAYS=30
```

New variables:

| Variable | Default | What it does |
|---|---|---|
| `ACCOUNTS_USER_DELETION_ENABLED` | `False` | Shows the "Danger zone" and turns on the user endpoints. When `False`, only admins can delete accounts. |
| `ACCOUNTS_USER_DELETION_ADMIN_ENABLED` | `True` | Shows the "Delete" action on the admin users page. |
| `ACCOUNTS_USER_DELETION_ALLOWED_ROLES` | `[]` | Only users with one of these roles can delete their own account. Empty means every user. |
| `ACCOUNTS_USER_DELETION_EXCLUDED_ROLES` | `[]` | Users with one of these roles can't delete their own account. Wins over the allowed list. |
| `ACCOUNTS_USER_DELETION_ALLOWED_USERS_FUNC` | `None` | Import path of a function that gets the user and returns `True` or `False`. For rules that roles can't express. It runs after the role checks. |
| `ACCOUNTS_USER_DELETION_LINK_MAX_AGE` | `86400` | Seconds the link in the confirmation email stays valid (24 hours). |
| `ACCOUNTS_USER_DATA_CHECK` | `"warn"` | `"warn"` logs unlabelled personal data at startup. `"error"` refuses to start. The default changes to `"error"` once every invenio-* module is labelled. |
| `RDM_USER_DELETION_RECORD_AGE_DAYS` | `30` | Blocks deletion when the user owns a published record older than this. Younger records are tombstoned with the account. `None` turns the blocker off, so every record is tombstoned. |
| `COMMUNITIES_USER_DELETION_BLOCK_SOLE_OWNER` | `True` | Blocks deletion when the user is the only owner of a community. |

Variables that already exist, or are proposed elsewhere, and affect how long personal data stays:

| Variable | Default | Where |
|---|---|---|
| `JOBS_LOGGING_RETENTION_DAYS` | `90` | invenio-jobs. Job logs are deleted after this many days. |
| `AUDIT_LOGS_RETENTION_DEFAULT` | `13` (months) | Proposed in [invenio-audit-logs#31](https://github.com/inveniosoftware/invenio-audit-logs/pull/31). Used for every action without its own value. |
| `AUDIT_LOGS_RETENTION` | `{}` | Proposed in [invenio-audit-logs#31](https://github.com/inveniosoftware/invenio-audit-logs/pull/31). Months per action, or `KEEP_FOREVER`. |

#### Who can delete their own account

Instance managers decide which users can delete their own account. A user who is not allowed doesn't get the "Delete account" button. The "Danger zone" tells them to contact the instance's support instead, and an admin can still delete the account.

Some examples:

```python
# invenio.cfg

# Everyone except admins and curators.
ACCOUNTS_USER_DELETION_EXCLUDED_ROLES = ["administration", "curator"]

# Only a test group, while trying the feature.
ACCOUNTS_USER_DELETION_ALLOWED_ROLES = ["deletion-pilot"]

# Only users that never logged in with ORCID, GitHub or another provider.
ACCOUNTS_USER_DELETION_ALLOWED_USERS_FUNC = "my_site.user_deletion:has_no_linked_accounts"
```

```python
# my_site/user_deletion.py
def has_no_linked_accounts(user):
    """Return True when the user has no linked external account."""
    linked_accounts = user.external_identifiers
    return len(linked_accounts) == 0
```

The same rules are the default of `can_delete_own_account` in the users permission policy, so the button, the summary page and the API all agree.

### What is mandatory and what is optional

Mandatory, for every invenio-* module and for every instance that adds its own models:

- **Labels.** Every table, index and audit log schema that holds personal data has them. Without labels, the generated deletion misses data and nobody notices.
- **The checks.** They run in the CI of each module and at the startup of each instance. While the modules are being labelled they only warn (`ACCOUNTS_USER_DATA_CHECK = "warn"`). After that, a missing label stops the app.

Optional, decided by each instance manager:

- **Users deleting their own account.** Off by default (`ACCOUNTS_USER_DELETION_ENABLED`). Laws differ between countries, and some instances prefer to handle requests by hand.
- **Admins deleting accounts.** On by default. It uses the same code as the user's button.
- **Who can delete their own account.** See [Who can delete their own account](#who-can-delete-their-own-account).
- **Blockers and their limits.** For example the record age.
- **Retention periods.** This RFC doesn't force the removal of data after a fixed time. Retention settings (job logs, audit logs) keep their defaults, and each instance sets them to match its legal needs.

### What a module maintainer has to do

Once, when the RFC is implemented:

1. Add a policy to every table: `__table_args__ = {"info": {"user_data": "none" | "anonymize" | "delete"}}`.
2. In `anonymize` and `delete` tables, label the columns that the defaults don't cover (`scrub` or `keep`).
3. Run the tests. The startup check lists anything still missing.

On every later PR, the PR template has a checkbox: "I labelled any personal data I added". It covers these cases:

| You add... | You do... |
|---|---|
| A new table | Give it a policy. |
| A column in an `anonymize` or `delete` table | Label it, unless it is a FK to the user or one of the default columns. |
| A column that copies a user value (email, username) | Label it `scrub` with `copy_of`. |
| A field in a JSON column | Label it in the marshmallow schema or the JSONSchema. |
| An index built from a table | Register it with `register_index()` in your `user_data.py`. |
| A direct write to OpenSearch | Avoid it. If you must, declare the index policy in `_meta` and ask to be added to the allowed list. |
| An audit log action | Label every field of its `metadata_schema`. |

### Where the code lives

The core is one new package in `invenio-accounts`, since the main user model lives there. The names follow the PoC.

```
invenio_accounts/
└── user_data/
    ├── __init__.py     # Public API. Re-exports the functions below.
    ├── labels.py       # LABELS, POLICIES, DEFAULTS, classify(), get_table_policy()
    ├── prevention.py   # find_user_linked_tables(), check_all_user_data()
    ├── policy.py       # build_policy_strategy(), build_where(),
    │                   # build_delete_statements()
    ├── registry.py     # register_external_delete(), register_index(),
    │                   # register_blocker(), register_after_delete()
    ├── events.py       # The after_configured hook: runs the checks, builds the plan.
    ├── api.py          # get_blockers(), delete_user_data()
    └── tasks.py        # Celery task: runs the deletion, then the after-delete hooks.
```

Modules that need more than column labels (blockers, reindexing, audit logs) add one file, `user_data.py`, and register it with the `invenio_accounts.user_data` entry point. This way `invenio-accounts` never imports them. It runs whatever is registered.

```toml
# pyproject.toml of invenio-communities
[project.entry-points."invenio_accounts.user_data"]
invenio_communities = "invenio_communities.user_data:register"
```

```python
# invenio_communities/user_data.py
def register(registry):
    """Register what invenio-communities does when a user is deleted."""
    registry.register_blocker("sole-community-owner", is_sole_community_owner)
    registry.register_after_delete("reindex-community-members", reindex_members_of_user)
```

Where the rest of the changes go:

| Repository | File | Change |
|---|---|---|
| invenio-accounts | `invenio_accounts/user_data/` | The package above. |
| invenio-accounts | `invenio_accounts/models.py` | Labels on its own tables. |
| invenio-accounts | `invenio_accounts/config.py` | The `ACCOUNTS_USER_DELETION_*` and `ACCOUNTS_USER_DATA_CHECK` variables. |
| invenio-users-resources | `services/users/service.py` | `deletion_summary()`, `request_deletion()`, `confirm_deletion()`, and `delete()` for admins. |
| invenio-users-resources | `resources/users/config.py` | The new routes, next to `block` and `restore`. |
| invenio-users-resources | `services/permissions.py` | `can_delete_own_account` and `can_delete`. |
| invenio-users-resources | `user_data.py` | Reindex of the `users` index after deletion. |
| invenio-userprofiles | `invenio_userprofiles/settings/profile.html` (template) | The "Danger zone". |
| invenio-app-rdm | `administration/users/users.py` | The "Delete" action, next to "Block" and "Restore". |
| invenio-rdm-records | `user_data.py` | Blocker for published records older than `RDM_USER_DELETION_RECORD_AGE_DAYS`. Tombstones the younger ones. |
| invenio-communities | `user_data.py` | Blocker for the only owner of a community. Reindex of community members. |
| invenio-audit-logs | `ext.py`, `user_data.py` | Label check when actions load. Its delete statement. |
| Every module in [Personal data in invenio-* modules](#Personal-data-in-invenio--modules) | `models.py`, schemas | Labels. |

Tests:

| File | What it tests |
|---|---|
| `invenio-accounts/tests/user_data/` | Labels, checks, the generated plan and the deletion. |
| `<module>/tests/test_user_data.py` | Each module: its labels pass the check, its blockers and hooks work. |
| `invenio-app-rdm/tests/user_data/test_direct_writes.py` | The scan for direct OpenSearch writes ([Checks](#checks), problem 3). |
| `invenio-app-rdm/tests/user_data/plan.snapshot.sql` | The generated plan, committed. A PR that changes what deletion does shows it in the diff. |

The whole flow (Postgres, OpenSearch and audit logs together) runs in the PoC: https://github.com/ciurana-life/user-deletion-poc/tree/opensearch _AI disclaimer: The OpenSearch/audit log code was completely generated by AI_

### Personal data in invenio-* modules

The places we found in invenio-* modules (and the libraries they use) that store personal data. They were checked against the versions locked in zenodo-rdm v29.0.0, on 2026-11-26. Code that only exists in Zenodo is left out. A few folders were not fully checked yet (the notifications, fixtures and OAI-PMH code of invenio-rdm-records, and the views of invenio-oauth2server).

| Repository | Stores | Personal data | What changes |
|---|---|---|---|
| invenio-accounts | Postgres: `accounts_user`, `accounts_user_login_information`, `accounts_user_session_activity`, `accounts_useridentity`, `accounts_domains` | email, username, display name, full name, affiliations, IP, browser and device, session id, external ids | Hosts the core. Labels on its tables. `accounts_user` is anonymized. Login and session rows are deleted. |
| invenio-users-resources | OpenSearch: `users`, `domains` | copies of the account fields | Reindex after deletion. |
| invenio-communities | OpenSearch: `communitymembers-members`, `communitymembers-archivedinvitations` | copies of email, username, full name, affiliations | Reindex after deletion. Sole owner blocker. |
| invenio-requests | Postgres: `request_events.json`. OpenSearch: `requests`, `requestevents` | email of guests in `created_by`, email and full name in the payload | JSON labels. Reindex after deletion. |
| invenio-rdm-records | Postgres: `rdm_records_access_request_tokens`, `rdm_records_secret_links`, access request payloads, creators and contributors in records and drafts, tombstone citation. OpenSearch: stats events | email, name, affiliations, external ids, IP, session id, user agent | Labels and JSONSchema labels. 8 audit log actions labelled. Record age blocker. |
| invenio-drafts-resources | Postgres: `audit_logs_metadata.json` (5 audit log actions) | IP, session id | Labels on `metadata_schema`. |
| invenio-audit-logs | Postgres: `audit_logs_metadata`. OpenSearch: `auditlog` | email, username, IP, session id | Label check at startup. Own delete statement. |
| invenio-oauthclient | Postgres: `oauthclient_remoteaccount.extra_data`. Redis: session | external ids, names, email, username | `extra_data` gets one label for the whole value. Linked accounts and tokens are deleted. |
| invenio-vcs, invenio-webhooks | Postgres: `vcs_repositories`, `github_repositories`, `webhooks_events.payload` | GitHub user and repository names | Labels. |
| invenio-jobs | Postgres: `jobs_job.notifications`. OpenSearch: `job-logs` | email, and anything written to the logs | Labels. Job logs follow `JOBS_LOGGING_RETENTION_DAYS`. |
| invenio-checks | Postgres: `checks_run.result` | values copied from records (names) | One label for the whole value. |
| invenio-vocabularies | Postgres: `name_metadata`. OpenSearch: `names` | names, ORCID iDs, affiliations | Public data about people, not linked to an account. Stays (see [Unresolved questions](#unresolved-questions)). |
| invenio-stats | Celery queue: stats events | IP, session id, user agent | None. Events are anonymized before they are indexed. |
| invenio-notifications, invenio-mail | Celery queue: notification and email tasks | email, name, username | None. Messages are short-lived. |
| sqlalchemy-continuum | Postgres: `transaction.remote_addr` | IP | Label. Check whether Invenio fills it. |
| flask-kvsession-invenio, flask-login | Redis: sessions | session id, IP, user agent | The user's sessions are deleted. |
| flask-limiter | Redis: rate limit keys | IP, user agent | None. Keys expire on their own. |

The full list, with the file and line of each place, is in [Appendix B](#Appendix-b-full-list-of-personal-data).

## How we teach this

- A docs page on the Invenio docs site: "My model stores personal data". It explains the policies, the labels, `copy_of`, JSON labels, and how to read the startup error. The table in [What a module maintainer has to do](#what-a-module-maintainer-has-to-do) is its starting point.
- A checkbox in the PR template of every invenio-* repository: "I labelled any personal data I added", with a link to that page.
- The error shown when data is not labelled links to that page too.

## Drawbacks

Every Invenio repository that stores data needs to be updated and all personal data labelled.

The PR checklist needs to be updated so that developers do an extra final check that they did not add any unlabelled personal data ([Checks](#checks), problem 1).

All current maintainers of Invenio need to be notified of this new way of working.

Documentation needs to be written.

## Alternatives

Inspired by:
* [DELF: Safeguarding deletion correctness in online social networks](https://engineering.fb.com/2020/08/12/security/delf/)

Other ideas that were discarded and why:

1. Only a test in `invenio-app-rdm` that looks for new unlabelled personal data. The assumption is that it is the last "build point" of an Invenio app, so everything goes there eventually. The problem is that a developer might change an existing Invenio package without building the entire project locally, and the CI of each package does not build the entire project, it only tests its own package. That is why the label checks run in each package. The `invenio-app-rdm` test for direct OpenSearch writes is only an extra safety net.

2. Forcing all data to have a path of foreign keys back to the user, and extending that to OpenSearch. Without labels, data might still be copied by hand, or a developer might just forget, and there is no way of finding out.

3. Forcing a label on every column and index. A policy on every table and index is enough.

4. Not using labels, and trusting that developers will update the deletion code. This is too optimistic: the project has many packages and maintainers.

## Unresolved questions

- [ ] Optional admin approval step before the confirmation email, asked by Samk13 in [product-rdm#240](https://github.com/inveniosoftware/product-rdm/discussions/240).
- [ ] Record content (creators, contributors, tombstone citations) and the names vocabulary stay. Write down why.
- [ ] Are guests in scope? They have no account, and their data is stored by email.



## Resources/Timeline

Victor Ciurana 

## Appendix A: PoC code

<details>
<summary><-- CLICK THIS ARROW - The startup check</summary>

```python
from sqlalchemy import event
from sqlalchemy.orm import Mapper
from .db import db

DEFAULTS = {"id": "keep", "created": "keep", "updated": "keep", "version_id": "keep"}
"""Labels for common columns that don't need annotating."""

USER_TABLE = "accounts_user"
"""Table name of the user object."""

LABELS = ("ref", "scrub", "keep")
"""Allowed column labels: ``db.Column(..., info={"user_data": <label>})``."""

POLICIES = ("delete", "anonymize")
"""Allowed table policies: ``__table_args__ = {"info": {"user_data": <policy>}}``."""

def parents(table_or_column):
    """Return the names of the tables that a table or column points to via FKs."""
    return {fk.target_fullname.split(".")[0] for fk in table_or_column.foreign_keys}


def classify(col, linked): # TODO - might be good to annotate types here -> (LABELS | None)
    """Return the label of a column, or None if it is not classified."""
    if "user_data" in col.info:
        return col.info["user_data"]
    if parents(col) & linked:
        return "ref"
    return DEFAULTS.get(col.key)

def find_user_linked_tables(metadata):
    """Return the names of every table that leads to the user, at any depth."""
    linked = {USER_TABLE}
    changed = True
    while changed:
        changed = False
        for table in metadata.tables.values():
            if table.name not in linked and (parents(table) & linked or "user_data" in table.info):
                linked.add(table.name)
                changed = True
    return linked

def check_all_user_data(metadata, user_linked_tables):
    """Return a list of human-readable errors for unclassified user data."""
    errors = []
    for name in sorted(user_linked_tables):
        table = metadata.tables.get(name)
        if table is None:
            continue
        if name != USER_TABLE and table.info.get("user_data") not in POLICIES:
            errors.append(f"{name}: set the arguments etc etc")
        for col in table.columns:
            label = classify(col, user_linked_tables)
            if label is None:
                errors.append(f"{name}.{col.key}: missing info= etc etc")
            elif label not in LABELS:
                errors.append(f"{name}.{col.key}: unknown label {label!r}, use one of {LABELS}")
    return errors


# TODO - remove this comment block in final version.
"""
``after_configured``
SQLAlchemy will fire that event at the end of ``configure_mappers()``
that is called at app startup.
InvenioDB init_db:
\```python
        # All models should be loaded by now.
        sa.orm.configure_mappers()
\```
"""

@event.listens_for(Mapper, "after_configured")
def check_user_data():
    """Refuse to start if any user data is unclassified.
    
    Also builds the delete strategy.

    Note: it fires only once per process, so in a test run, only the first
    test that creates the app reports the error.
    """
    user_linked_tables = find_user_linked_tables(db.metadata)

    # Stop if data is not classified
    if errors := check_all_user_data(db.metadata, user_linked_tables):
        # TODO - make it a way nicer print.
        raise TypeError("Unclassified user data:\n " + "\n ".join(errors) + "\n Please visit ... for more info")
    
```
</details>

<details>
<summary><-- CLICK THIS ARROW - Generating the deletion SQL (added to the code above)</summary>

```python
USER_TABLE = "accounts_user"
"""Table name of the user object."""

USER_ID = sa.bindparam("target_user_id")
"""Placeholder for the user id. The real value is passed when the statements run.

It can't be called "user_id": in an UPDATE, SQLAlchemy reserves bind names that
match a column name, and tables like posts have a "user_id" column.
"""

DELETE_STATEMENTS = []
"""DELETE and UPDATE statements, children first. Filled at startup."""

EXTERNAL_DELETE_STATEMENTS = {}
"""Statements added by other packages for data the foreign keys can't see,
keyed by a name. For example the audit logs, which store the user id without
a foreign key. The startup hook doesn't clear them.
"""


def classify(col, linked):  # TODO - might be good to annotate types here -> (LABELS | None)
    """Return the label of a column, or None if it is not classified."""
    if "user_data" in col.info:
        return col.info["user_data"]
    if parents(col) & linked:
        return "ref"
    return DEFAULTS.get(col.key)


def get_table_policy(table):
    """Return "delete" or "anonymize" for a table.

    The user table has no policy label. It is always anonymized, because its
    row must stay for foreign keys (for example from comments).
    """
    if table.name == USER_TABLE:
        return "anonymize"
    return table.info["user_data"]


def register_external_delete(name, statement):
    """Add a statement that runs when a user is deleted.

    Registering the same name again replaces it, so creating the app twice
    (for example in tests) doesn't run it twice.
    """
    EXTERNAL_DELETE_STATEMENTS[name] = statement


def build_policy_strategy(metadata, user_linked_tables):
    """Return what to do with each user-linked table, children first.

    For example, one item of the returned list:
        {
            "table": "thumbnail",
            "policy": "delete",
            "refs": [{"column": "post", "points_to": "posts", "target_column": "id"}],
            "scrub": [],
            "keep": ["id", "img", "created", "updated"],
        }
    """
    strategy = []

    tables_parents_first = metadata.sorted_tables
    tables_children_first = reversed(tables_parents_first)

    for table in tables_children_first:
        if table.name not in user_linked_tables:
            continue

        refs = []
        scrub = []
        keep = []
        for column in table.columns:
            label = classify(column, user_linked_tables)

            if label == "scrub":
                scrub.append(column.key)
                continue

            if label == "keep":
                keep.append(column.key)
                continue

            # label == "ref": write down where it points, the WHERE clause needs it.
            for foreign_key in column.foreign_keys:
                refs.append({
                    "column": column.key,
                    "points_to": foreign_key.column.table.name,
                    "target_column": foreign_key.column.key,
                })

        strategy.append({
            "table": table.name,
            "policy": get_table_policy(table),
            "refs": refs,
            "scrub": scrub,
            "keep": keep,
        })

    return strategy


def index_by_table(strategy):
    """Return the strategy as a dict keyed by table name."""
    strategy_by_table = {}
    for item in strategy:
        strategy_by_table[item["table"]] = item
    return strategy_by_table


def build_where(table_name, strategy_by_table, metadata):
    """Return a WHERE clause that selects one user's rows in this table.

    For example, for "thumbnail" it returns:
        thumbnail.post IN (SELECT posts.id FROM posts WHERE posts.user_id = :target_user_id)
    """
    table = metadata.tables[table_name]

    if table_name == USER_TABLE:
        return table.c.id == USER_ID

    refs = strategy_by_table[table_name]["refs"]

    direct_refs = []
    for ref in refs:
        if ref["points_to"] == USER_TABLE:
            direct_refs.append(ref)

    conditions = []

    # The table points straight at the user: only use those columns.
    if direct_refs:
        for ref in direct_refs:
            column = table.c[ref["column"]]
            conditions.append(column == USER_ID)
        return sa.or_(*conditions)

    # No direct ref: select the parent's rows for this user first,
    # then match this column against their ids.
    for ref in refs:
        column = table.c[ref["column"]]
        parent_table = metadata.tables[ref["points_to"]]
        parent_column = parent_table.c[ref["target_column"]]

        parent_where = build_where(ref["points_to"], strategy_by_table, metadata)
        parent_ids = sa.select(parent_column).where(parent_where)
        conditions.append(column.in_(parent_ids))

    return sa.or_(*conditions)


def build_delete_statements(strategy, metadata):
    """Return the DELETE and UPDATE statements, children first.

    For example, for the PoC models:
        DELETE FROM meta_thumbnail WHERE meta_thumbnail.post IN (SELECT thumbnail.id ...)
        DELETE FROM thumbnail WHERE thumbnail.post IN (SELECT posts.id ...)
        UPDATE posts SET body=NULL WHERE posts.user_id = :target_user_id
        UPDATE accounts_user SET email=NULL, ... WHERE accounts_user.id = :target_user_id
    """
    strategy_by_table = index_by_table(strategy)
    statements = []

    for item in strategy:
        table = metadata.tables[item["table"]]
        where = build_where(item["table"], strategy_by_table, metadata)

        if item["policy"] == "delete":
            statements.append(sa.delete(table).where(where))
            continue

        # For example comments: kept, nothing to scrub.
        if not item["scrub"]:
            continue

        empty_values = {}
        for column_name in item["scrub"]:
            empty_values[column_name] = None
        statements.append(sa.update(table).where(where).values(empty_values))

    return statements


def delete_user_data(session, user_id):
    """Run every delete statement for one user, in one transaction."""
    parameters = {"target_user_id": user_id}

    # External statements first: they only update their own tables (for
    # example audit logs) and don't depend on the foreign-key ones.
    for statement in EXTERNAL_DELETE_STATEMENTS.values():
        session.execute(statement, parameters)

    for statement in DELETE_STATEMENTS:
        session.execute(statement, parameters)

    session.commit()
```

</details>

## Appendix B: Full list of personal data

<details>
<summary><-- CLICK THIS ARROW - (AI GENERATED SCAN) The full list, with the file and line of each place (149 rows)</summary>

| Repository | Store | Where | Data | Source |
|---|---|---|---|---|
| flask-kvsession-invenio | Redis | `<sid_s>` | session_id | `flask_kvsession/__init__.py:68` |
| flask-limiter | Redis | `LIMITER/<user_agent><ip>/<scope>/<limit>` | ip, user_agent | `flask_limiter/_extension.py:1060` |
| flask-login | Redis | `<sid_s>->_id` | ip, user_agent | `src/flask_login/utils.py:396` |
| invenio-accounts | Postgres | `accounts_domains.domain` | email | `invenio_accounts/models.py:609` |
| invenio-accounts | Postgres | `accounts_user.displayname` | username | `invenio_accounts/models.py:152` |
| invenio-accounts | Postgres | `accounts_user.domain` | email | `invenio_accounts/models.py:158` |
| invenio-accounts | Postgres | `accounts_user.email` | email | `invenio_accounts/models.py:155` |
| invenio-accounts | Postgres | `accounts_user.password` | email | `invenio_accounts/models.py:161` |
| invenio-accounts | Postgres | `accounts_user.profile->affiliations` | affiliation | `invenio_accounts/profiles/schemas.py:43` |
| invenio-accounts | Postgres | `accounts_user.profile->full_name` | name | `invenio_accounts/profiles/schemas.py:42` |
| invenio-accounts | Postgres | `accounts_user.username` | username | `invenio_accounts/models.py:149` |
| invenio-accounts | Postgres | `accounts_user_login_information.current_login_ip` | ip | `invenio_accounts/models.py:412` |
| invenio-accounts | Postgres | `accounts_user_login_information.last_login_ip` | ip | `invenio_accounts/models.py:409` |
| invenio-accounts | Postgres | `accounts_user_session_activity.browser` | user_agent | `invenio_accounts/models.py:456` |
| invenio-accounts | Postgres | `accounts_user_session_activity.browser_version` | user_agent | `invenio_accounts/models.py:459` |
| invenio-accounts | Postgres | `accounts_user_session_activity.country` | location | `invenio_accounts/models.py:453` |
| invenio-accounts | Postgres | `accounts_user_session_activity.device` | user_agent | `invenio_accounts/models.py:465` |
| invenio-accounts | Postgres | `accounts_user_session_activity.ip` | ip | `invenio_accounts/models.py:450` |
| invenio-accounts | Postgres | `accounts_user_session_activity.os` | user_agent | `invenio_accounts/models.py:462` |
| invenio-accounts | Postgres | `accounts_user_session_activity.sid_s` | session_id | `invenio_accounts/models.py:437` |
| invenio-accounts | Postgres | `accounts_useridentity.id` | external_id | `invenio_accounts/models.py:491` |
| invenio-accounts | Celery queue | `invenio_accounts.tasks.send_security_email:recipients` | email | `invenio_accounts/ext.py:209` |
| invenio-audit-logs | OpenSearch | `auditlog:metadata.ip_address` | ip | `invenio_audit_logs/records/mappings/templates/os-v2/auditlogs/datastream-auditlog-v2.0.0.json:63` |
| invenio-audit-logs | OpenSearch | `auditlog:metadata.session` | session_id | `invenio_audit_logs/records/mappings/templates/os-v2/auditlogs/datastream-auditlog-v2.0.0.json:63` |
| invenio-audit-logs | OpenSearch | `auditlog:user.email` | email | `invenio_audit_logs/records/mappings/templates/os-v2/auditlogs/datastream-auditlog-v2.0.0.json:50` |
| invenio-audit-logs | OpenSearch | `auditlog:user.username` | username | `invenio_audit_logs/records/mappings/templates/os-v2/auditlogs/datastream-auditlog-v2.0.0.json:49` |
| invenio-audit-logs | Postgres | `audit_logs_metadata.json->user.email` | email | `invenio_audit_logs/services/schema.py:58` |
| invenio-audit-logs | Postgres | `audit_logs_metadata.json->user.username` | username | `invenio_audit_logs/services/schema.py:52` |
| invenio-checks | Postgres | `checks_run.result->rule_results[].check_results[].value` | name, other | `invenio_checks/models.py:99` |
| invenio-communities | OpenSearch | `communitymembers-archivedinvitations-archivedinvitation-v1.0.0:user.email` | email | `invenio_communities/members/records/mappings/os-v2/communitymembers/archivedinvitations/archivedinvitation-v1.0.0.json:58` |
| invenio-communities | OpenSearch | `communitymembers-archivedinvitations-archivedinvitation-v1.0.0:user.preferences.timezone` | location | `invenio_communities/members/records/mappings/os-v2/communitymembers/archivedinvitations/archivedinvitation-v1.0.0.json:98` |
| invenio-communities | OpenSearch | `communitymembers-archivedinvitations-archivedinvitation-v1.0.0:user.profile.affiliations` | affiliation | `invenio_communities/members/records/mappings/os-v2/communitymembers/archivedinvitations/archivedinvitation-v1.0.0.json:80` |
| invenio-communities | OpenSearch | `communitymembers-archivedinvitations-archivedinvitation-v1.0.0:user.profile.full_name` | name | `invenio_communities/members/records/mappings/os-v2/communitymembers/archivedinvitations/archivedinvitation-v1.0.0.json:72` |
| invenio-communities | OpenSearch | `communitymembers-archivedinvitations-archivedinvitation-v1.0.0:user.username` | username | `invenio_communities/members/records/mappings/os-v2/communitymembers/archivedinvitations/archivedinvitation-v1.0.0.json:55` |
| invenio-communities | OpenSearch | `communitymembers-members-member-v1.0.0:user.email` | email | `invenio_communities/members/records/mappings/os-v2/communitymembers/members/member-v1.0.0.json:58` |
| invenio-communities | OpenSearch | `communitymembers-members-member-v1.0.0:user.preferences.timezone` | location | `invenio_communities/members/records/mappings/os-v2/communitymembers/members/member-v1.0.0.json:98` |
| invenio-communities | OpenSearch | `communitymembers-members-member-v1.0.0:user.profile.affiliations` | affiliation | `invenio_communities/members/records/mappings/os-v2/communitymembers/members/member-v1.0.0.json:80` |
| invenio-communities | OpenSearch | `communitymembers-members-member-v1.0.0:user.profile.full_name` | name | `invenio_communities/members/records/mappings/os-v2/communitymembers/members/member-v1.0.0.json:72` |
| invenio-communities | OpenSearch | `communitymembers-members-member-v1.0.0:user.username` | username | `invenio_communities/members/records/mappings/os-v2/communitymembers/members/member-v1.0.0.json:55` |
| invenio-drafts-resources | Postgres | `audit_logs_metadata.json->metadata.ip_address` | ip | `invenio_drafts_resources/auditlog/actions.py:29` |
| invenio-drafts-resources | Postgres | `audit_logs_metadata.json->metadata.session` | session_id | `invenio_drafts_resources/auditlog/actions.py:35` |
| invenio-jobs | OpenSearch | `job-logs:message` | email, name, external_id, affiliation | `invenio_jobs/logging/index_templates/os-v2/job-logs-v1.0.0.json:9` |
| invenio-jobs | Postgres | `jobs_job.notifications->emails[]` | email | `invenio_jobs/models.py:59` |
| invenio-mail | Celery queue | `invenio_mail.tasks.send_email:data.recipients` | email | `invenio_mail/tasks.py:45` |
| invenio-notifications | Celery queue | `invenio_notifications.tasks.broadcast_notification:notification.context.created_by.email` | email | `invenio_notifications/tasks.py:13` |
| invenio-notifications | Celery queue | `invenio_notifications.tasks.dispatch_notification:notification.context` | email, name, username, affiliation | `invenio_notifications/tasks.py:23` |
| invenio-notifications | Celery queue | `invenio_notifications.tasks.dispatch_notification:recipient.data.email` | email | `invenio_notifications/backends/email.py:36` |
| invenio-notifications | Celery queue | `invenio_notifications.tasks.dispatch_notification:recipient.data.profile.affiliations` | affiliation | `invenio_notifications/models.py:33` |
| invenio-notifications | Celery queue | `invenio_notifications.tasks.dispatch_notification:recipient.data.profile.full_name` | name | `invenio_notifications/models.py:33` |
| invenio-notifications | Celery queue | `invenio_notifications.tasks.dispatch_notification:recipient.data.username` | username | `invenio_notifications/models.py:33` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->department` | affiliation | `invenio_oauthclient/contrib/cern.py:325` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->email` | email | `invenio_oauthclient/contrib/eosc_aai.py:400` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->external_id` | external_id | `invenio_oauthclient/contrib/cern.py:502` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->family_name` | name | `invenio_oauthclient/contrib/eosc_aai.py:399` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->full_name` | name | `invenio_oauthclient/contrib/orcid.py:297` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->given_name` | name | `invenio_oauthclient/contrib/eosc_aai.py:398` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->id` | external_id | `invenio_oauthclient/contrib/github.py:238` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->keycloak_id` | external_id | `invenio_oauthclient/contrib/keycloak/handlers.py:103` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->login` | username | `invenio_oauthclient/contrib/github.py:238` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->orcid` | external_id | `invenio_oauthclient/contrib/orcid.py:296` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->person_id` | external_id | `invenio_oauthclient/contrib/cern_openid.py:181` |
| invenio-oauthclient | Postgres | `oauthclient_remoteaccount.extra_data->sub` | external_id | `invenio_oauthclient/contrib/eosc_aai.py:396` |
| invenio-oauthclient | Redis | `<sid_s>->oauth_token_<remote>_account_info` | email, name, username, external_id | `invenio_oauthclient/handlers/authorized.py:111` |
| invenio-oauthclient | Redis | `<sid_s>->oauth_token_<remote>_response` | name, external_id, email | `invenio_oauthclient/handlers/authorized.py:112` |
| invenio-rdm-records | OpenSearch | `events-stats-file-download:country` | location | `invenio_rdm_records/records/stats/templates/events/file_download/os-v2/file-download-v1.0.0.json:40` |
| invenio-rdm-records | OpenSearch | `events-stats-file-download:referrer` | other | `invenio_rdm_records/records/stats/templates/events/file_download/os-v2/file-download-v1.0.0.json:58` |
| invenio-rdm-records | OpenSearch | `events-stats-file-download:unique_session_id` | session_id | `invenio_rdm_records/records/stats/templates/events/file_download/os-v2/file-download-v1.0.0.json:52` |
| invenio-rdm-records | OpenSearch | `events-stats-file-download:visitor_id` | other | `invenio_rdm_records/records/stats/templates/events/file_download/os-v2/file-download-v1.0.0.json:43` |
| invenio-rdm-records | OpenSearch | `events-stats-record-view:country` | location | `invenio_rdm_records/records/stats/templates/events/record_view/os-v2/record-view-v1.0.0.json:20` |
| invenio-rdm-records | OpenSearch | `events-stats-record-view:referrer` | other | `invenio_rdm_records/records/stats/templates/events/record_view/os-v2/record-view-v1.0.0.json:38` |
| invenio-rdm-records | OpenSearch | `events-stats-record-view:unique_session_id` | session_id | `invenio_rdm_records/records/stats/templates/events/record_view/os-v2/record-view-v1.0.0.json:35` |
| invenio-rdm-records | OpenSearch | `events-stats-record-view:visitor_id` | other | `invenio_rdm_records/records/stats/templates/events/record_view/os-v2/record-view-v1.0.0.json:23` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.contributors[].affiliations[].name` | affiliation | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:9` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.contributors[].person_or_org.family_name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:299` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.contributors[].person_or_org.given_name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:296` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.contributors[].person_or_org.identifiers[].identifier` | external_id | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:302` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.contributors[].person_or_org.name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:290` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.creators[].affiliations[].name` | affiliation | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:9` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.creators[].person_or_org.family_name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:299` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.creators[].person_or_org.given_name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:296` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.creators[].person_or_org.identifiers[].identifier` | external_id | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:302` |
| invenio-rdm-records | Postgres | `rdm_drafts_metadata.json->metadata.creators[].person_or_org.name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:290` |
| invenio-rdm-records | Postgres | `rdm_records_access_request_tokens.email` | email | `invenio_rdm_records/requests/access/models.py:47` |
| invenio-rdm-records | Postgres | `rdm_records_access_request_tokens.full_name` | name | `invenio_rdm_records/requests/access/models.py:50` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.contributors[].affiliations[].name` | affiliation | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:9` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.contributors[].person_or_org.family_name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:299` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.contributors[].person_or_org.given_name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:296` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.contributors[].person_or_org.identifiers[].identifier` | external_id | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:302` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.contributors[].person_or_org.name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:290` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.creators[].affiliations[].name` | affiliation | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:9` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.creators[].person_or_org.family_name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:299` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.creators[].person_or_org.given_name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:296` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.creators[].person_or_org.identifiers[].identifier` | external_id | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:302` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->metadata.creators[].person_or_org.name` | name | `invenio_rdm_records/records/jsonschemas/records/definitions-v2.0.0.json:290` |
| invenio-rdm-records | Postgres | `rdm_records_metadata.json->tombstone.citation_text` | name | `invenio_rdm_records/records/jsonschemas/records/record-v6.0.0.json:376` |
| invenio-rdm-records | Postgres | `rdm_records_secret_links.description` | name, email | `invenio_rdm_records/secret_links/models.py:54` |
| invenio-rdm-records | Postgres | `request_metadata.json->created_by.email` | email | `invenio_rdm_records/requests/entity_resolvers.py:211` |
| invenio-rdm-records | Postgres | `request_metadata.json->payload.email` | email | `invenio_rdm_records/requests/access/requests.py:375` |
| invenio-rdm-records | Postgres | `request_metadata.json->payload.full_name` | name | `invenio_rdm_records/requests/access/requests.py:376` |
| invenio-rdm-records | Celery queue | `stats-file-download:ip_address` | ip | `invenio_rdm_records/resources/stats/event_builders.py:82` |
| invenio-rdm-records | Celery queue | `stats-file-download:session_id` | session_id | `invenio_rdm_records/resources/stats/event_builders.py:82` |
| invenio-rdm-records | Celery queue | `stats-file-download:user_agent` | user_agent | `invenio_rdm_records/resources/stats/event_builders.py:82` |
| invenio-rdm-records | Celery queue | `stats-record-view:ip_address` | ip | `invenio_rdm_records/resources/stats/event_builders.py:113` |
| invenio-rdm-records | Celery queue | `stats-record-view:session_id` | session_id | `invenio_rdm_records/resources/stats/event_builders.py:113` |
| invenio-rdm-records | Celery queue | `stats-record-view:user_agent` | user_agent | `invenio_rdm_records/resources/stats/event_builders.py:113` |
| invenio-requests | OpenSearch | `requestevents-requestevent-v1.0.0:created_by.email` | email | `invenio_requests/records/mappings/os-v2/requestevents/requestevent-v1.0.0.json:6` |
| invenio-requests | OpenSearch | `requests-request-v1.0.0:created_by.email` | email | `invenio_requests/records/mappings/os-v2/requests/request-v1.0.0.json:7` |
| invenio-requests | OpenSearch | `requests-request-v1.0.0:last_reply.created_by.email` | email | `invenio_requests/records/mappings/os-v2/requests/request-v1.0.0.json:7` |
| invenio-requests | OpenSearch | `requests-request-v1.0.0:payload.email` | email | `invenio_requests/records/mappings/os-v2/requests/request-v1.0.0.json:86` |
| invenio-requests | OpenSearch | `requests-request-v1.0.0:payload.full_name` | name | `invenio_requests/records/mappings/os-v2/requests/request-v1.0.0.json:86` |
| invenio-requests | Postgres | `request_events.json->created_by.email` | email | `invenio_requests/records/api.py:88` |
| invenio-stats | Celery queue | `stats-file-download:ip_address` | ip | `invenio_stats/utils.py:105` |
| invenio-stats | Celery queue | `stats-file-download:session_id` | session_id | `invenio_stats/utils.py:108` |
| invenio-stats | Celery queue | `stats-file-download:user_agent` | user_agent | `invenio_stats/utils.py:106` |
| invenio-stats | Celery queue | `stats-record-view:ip_address` | ip | `invenio_stats/utils.py:105` |
| invenio-stats | Celery queue | `stats-record-view:session_id` | session_id | `invenio_stats/utils.py:108` |
| invenio-stats | Celery queue | `stats-record-view:user_agent` | user_agent | `invenio_stats/utils.py:106` |
| invenio-users-resources | OpenSearch | `domains-domain-v1.0.0:domain` | other | `invenio_users_resources/records/mappings/os-v2/domains/domain-v1.0.0.json:24` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:current_login_ip` | ip | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:107` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:domain` | other | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:166` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:email` | email | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:153` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:email_hidden` | email | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:163` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:identities` | external_id | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:185` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:last_login_ip` | ip | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:113` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:preferences.timezone` | location | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:219` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:profile.affiliations` | affiliation | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:200` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:profile.full_name` | name | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:195` |
| invenio-users-resources | OpenSearch | `users-user-v3.0.0:username` | username | `invenio_users_resources/records/mappings/os-v2/users/user-v3.0.0.json:143` |
| invenio-vcs | Postgres | `github_repositories.name` | external_id | `invenio_vcs/upgrade_scripts/migrate_github_to_vcs.py:39` |
| invenio-vcs | Postgres | `oauthclient_remoteaccount.extra_data->name` | name | `invenio_vcs/service.py:392` |
| invenio-vcs | Postgres | `vcs_repositories.name` | external_id | `invenio_vcs/models.py:123` |
| invenio-vocabularies | OpenSearch | `names-name-v2.0.0:affiliations.id` | affiliation | `invenio_vocabularies/contrib/names/mappings/os-v2/names/name-v2.0.0.json:121` |
| invenio-vocabularies | OpenSearch | `names-name-v2.0.0:affiliations.name` | affiliation | `invenio_vocabularies/contrib/names/mappings/os-v2/names/name-v2.0.0.json:124` |
| invenio-vocabularies | OpenSearch | `names-name-v2.0.0:family_name` | name | `invenio_vocabularies/contrib/names/mappings/os-v2/names/name-v2.0.0.json:101` |
| invenio-vocabularies | OpenSearch | `names-name-v2.0.0:given_name` | name | `invenio_vocabularies/contrib/names/mappings/os-v2/names/name-v2.0.0.json:96` |
| invenio-vocabularies | OpenSearch | `names-name-v2.0.0:id` | external_id | `invenio_vocabularies/contrib/names/mappings/os-v2/names/name-v2.0.0.json:81` |
| invenio-vocabularies | OpenSearch | `names-name-v2.0.0:identifiers.identifier` | external_id | `invenio_vocabularies/contrib/names/mappings/os-v2/names/name-v2.0.0.json:106` |
| invenio-vocabularies | OpenSearch | `names-name-v2.0.0:name` | name | `invenio_vocabularies/contrib/names/mappings/os-v2/names/name-v2.0.0.json:90` |
| invenio-vocabularies | Postgres | `name_metadata.json->affiliations[].id` | affiliation | `invenio_vocabularies/contrib/names/jsonschemas/names/name-v1.0.0.json:57` |
| invenio-vocabularies | Postgres | `name_metadata.json->affiliations[].name` | affiliation | `invenio_vocabularies/contrib/names/jsonschemas/names/name-v1.0.0.json:60` |
| invenio-vocabularies | Postgres | `name_metadata.json->family_name` | name | `invenio_vocabularies/contrib/names/jsonschemas/names/name-v1.0.0.json:24` |
| invenio-vocabularies | Postgres | `name_metadata.json->given_name` | name | `invenio_vocabularies/contrib/names/jsonschemas/names/name-v1.0.0.json:21` |
| invenio-vocabularies | Postgres | `name_metadata.json->identifiers[].identifier` | external_id | `invenio_vocabularies/contrib/names/jsonschemas/names/name-v1.0.0.json:27` |
| invenio-vocabularies | Postgres | `name_metadata.json->name` | name | `invenio_vocabularies/contrib/names/jsonschemas/names/name-v1.0.0.json:18` |
| invenio-vocabularies | Postgres | `name_metadata.pid` | external_id | `invenio_vocabularies/contrib/names/names.py:44` |
| invenio-vocabularies | Celery queue | `write_entry:entry` | name, external_id, affiliation | `invenio_vocabularies/datastreams/writers.py:213` |
| invenio-vocabularies | Celery queue | `write_many_entry:entries` | name, external_id, affiliation | `invenio_vocabularies/datastreams/writers.py:224` |
| invenio-webhooks | Postgres | `webhooks_events.payload` | external_id, username, avatar | `invenio_webhooks/models.py:237` |
| sqlalchemy-continuum | Postgres | `transaction.remote_addr` | ip | `sqlalchemy_continuum/transaction.py:151` |

</details>
