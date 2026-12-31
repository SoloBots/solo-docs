---
icon: lucide/tags
---

# Label Studio

We label images and videos in Label Studio at <https://labelstudio.berlin-united.com>.
It runs from [our own fork](https://github.com/SoloBots/label-studio), because the open
source version has no single sign-on. How to create projects, import data and label is
the same as in the original, see the
[Label Studio documentation](https://labelstud.io/guide/).

## Logging in

Log in with your Keycloak account. Your Label Studio user is created at the first login.
Your groups in Keycloak decide what you see:

| Keycloak group | Label Studio |
| --- | --- |
| `/teams/solo-bots` | organization `solo-bots` |
| `/teams/berlin-united` | organization `berlin-united` |
| `/admin` | administrator, member of both organizations |

Nobody else can log in. Everybody in an organization sees and edits **all of its projects**,
and none of the other organization's.

Label Studio shows one organization at a time. If you are in both, switch in the account
menu at the top right (**Organization: ...**).

!!! note "Groups are read at the login"

    After somebody changed your groups in Keycloak, log out and in again. Adding or removing
    people inside Label Studio doesn't last: change the group instead.

## Using the API

Scripts use <https://labelstudio-api.berlin-united.com/api>. Create a personal access token
in your account settings. If your login is older than 5 minutes, you are asked to log in
again first. [Access tokens](https://labelstud.io/guide/access_tokens) in the original
documentation explains how to use the token with the Python SDK or plain HTTP.

A token belongs to your user, so a script sees the organization that you have selected
in the account menu.

## What our fork changes

- Login through Keycloak, with an organization for each group
- A search field on the projects page (press Enter), and projects sorted by title
- More room for the tracks when you annotate videos

[`FORK.md`](https://github.com/SoloBots/label-studio/blob/develop/FORK.md) lists the files of
each change. All settings of the login are in
[`label_studio/oidc_login/README.md`](https://github.com/SoloBots/label-studio/blob/develop/label_studio/oidc_login/README.md).

## Changing the fork

The main branch is `develop`, not `main`. Keep changes small and add them to `FORK.md`:
everything we change can conflict with the next update from upstream.

```sh
git fetch origin && git switch -c feat/my-change origin/develop
```

A pull request runs the login tests and builds the image. After the merge, GitHub Actions
pushes the image to `ghcr.io/solobots/label-studio`, tagged with the full commit hash.
Changes that only touch `docs/` or Markdown files build no image.

When you open the pull request, check that it goes to `SoloBots/label-studio`. GitHub
suggests the original repository for forks.

### Rolling out a new version

The cluster doesn't pick up new images by itself, because a new version can change the
database.

1. If you want the newest upstream version, merge it into the fork first. `FORK.md` has the
   steps.
2. Check that there is a recent database backup.
3. Set `tag` in `labelstudio/values.yaml` of the
   [deployment](https://github.com/SoloBots/deployment) repository to the full commit hash
   and merge. The database is migrated when the pod starts.

Backups, restoring and the data from before December 2026 are described in
`labelstudio/README.md` of the deployment repository.
