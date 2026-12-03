# Repository and release details (working notes, not public)

| Field | Guidance | Value |
|---|---|---|
| Repository name | Keep an existing name; a new one is short, recognisable and matches the entry point | |
| About (primary language) | One sentence on the concrete use; no adjective pile | |
| About (second language, if any) | The same fact, for the second README or other listings | |
| Topics | A few tags for the real use and type | |
| Homepage | A live demo or docs that actually load; leave empty if none | |
| README languages | From the request or the preferences file | |
| Cover | Path of the selected asset and its note | |
| Version | The project's real state; do not assume v0.1.0 | |
| Licence | The existing licence or the user's choice; never assume MIT | |
| Visibility and account | Exactly what the current task authorised | |

## Release notes

Create a release only for a version with something to install or download. Write it from `git log <prev-tag>..HEAD` and the diff, not from the chat:

- **What you can do now**: changes as user outcomes, newest and biggest first
- **Breaking changes and how to upgrade**
- **What is in it**: files or packages attached
- **Get started**: install or update command
- **Verified**: what was run, where; what was not
- **Known limits**

After publishing, record: repository URL, release URL, final commit, and the check of the cover and download. If not published, write "not published".
