---
type: home
---
# Home

Entry point of the vault. Each topic has one MOC (Map of Content) that lists every related note automatically, based on the `topics` property of each note.

## Topic maps
- [[MOC-Stub-Upgrades]] — Angular 22 / Node 26 / PHP 8.x / Go upgrades of the stub templates
- [[MOC-Gogs-CI]] — Gogs pre-receive lint hook, hoverlint, Jenkins, githooks
- [[MOC-Server-Devops]] — devops-165, arma.tora, nginx, networking concepts
- [[MOC-Laptop-Setup]] — fresh laptop install and dotfiles

## Inbox to process
```dataview
LIST
FROM "00-Inbox"
```

## Recent journal
```dataview
LIST
FROM "01-Journal"
WHERE type = "journal"
SORT date DESC
LIMIT 7
```

## Folders
| Folder | Purpose |
|---|---|
| `00-Inbox` | Unsorted scratch, process into the folders below |
| `01-Journal` | Daily notes (`YYYY-MM/YYYY-MM-DD`) and `Weekly/` reviews |
| `02-Projects` | Work with an end goal |
| `03-Areas` | Ongoing knowledge: runbooks, references, `Konsep/` (one concept per note) |
| `04-Archive` | Finished or old material |
| `Attachments` | Images and files embedded in notes |
| `Templates` | Daily Note, Runbook, Concept, Weekly Review |

## Conventions
- Every note has `type`, `topics` (and `status` where it applies). New topic: add a MOC and use the same slug in `topics`.
- Write a concept once in `03-Areas/Konsep`, link to it from journal notes via the `related` property.
