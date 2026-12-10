---
type: moc
topic: gogs-ci
---
# MOC: Gogs, hooks and CI

Lint on every push (pre-receive hook in Gogs), builds in Jenkins. Related: [[MOC-Server-Devops]].

## Notes
```dataview
TABLE type, status
FROM "02-Projects" OR "03-Areas" OR "00-Inbox"
WHERE contains(topics, "gogs-ci")
SORT type ASC, file.name ASC
```

## Journal
```dataview
LIST
FROM "01-Journal"
WHERE contains(topics, "gogs-ci")
SORT date ASC
```
