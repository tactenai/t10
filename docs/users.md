---
title: Manage users
audience: operator
kind: guide
status: current
summary: "Add people from the workbench or the command line, create sample accounts for testing roles, and get a token from a script."
---

# Manage users

Run every command here from the repository root. With the full stack, add `-f compose.all.yml` to each `docker compose` command.

## Add a person

**In the workbench.** Sign in as an admin at <http://127.0.0.1:28083>, open **Administration** in the sidebar, then **People**. Choose **Member** or **Admin** under **Invite as**, press **Create an invitation link**, and send the link to the person, who sets their own password. On the same page each person has **Roles**, **Reset link** and **Remove**.

**From the command line.** `authctl add-user` creates a user directly in PostgreSQL:

```sh
docker compose exec auth-server authctl add-user \
  --username="bob@acme.example" \
  --tenant-id="ten_acme" \
  --role="member"
```

You are prompted for the password, or set `AUTHCTL_PASSWORD`.

## Sample accounts for testing roles

To create sample accounts across several tenants, so you can test different permission levels:

```sh
docker compose exec auth-server authctl samples-add
```

This creates the following accounts, which all share the password `t10-sample-password`:

| Username | Role & Scope | Password |
| :--- | :--- | :--- |
| `sample-platform` | Platform Admin (access across all tenants) | `t10-sample-password` |
| `sample-acme-admin` | Tenant Admin of `Sample Acme` (`ten_sample-acme`) | `t10-sample-password` |
| `sample-globex-admin` | Tenant Admin of `Sample Globex` (`ten_sample-globex`) | `t10-sample-password` |
| `sample-member` | Regular Member in `Sample Acme` (no admin rights) | `t10-sample-password` |
| `sample-multi` | Member of both `Sample Acme` and `Sample Globex` | `t10-sample-password` |

To remove them when you're finished:

```sh
docker compose exec auth-server authctl samples-remove
```

## Sign in from a script

To mint an OAuth2 bearer token directly, for scripts, tests or command-line tools:

```sh
curl -fsS http://127.0.0.1:28081/v1/token \
  -d grant_type=password \
  -d client_id=t10-mac-client \
  -d username=felix@acme.example \
  -d password=change-me-enterprise-admin \
  -d tenant=ten_acme
```
