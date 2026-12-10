---
type: moc
topic: laptop-setup
---
# MOC: Laptop Setup

Fresh laptop install, dotfiles, Obsidian, Go, ssh.

## Notes
```dataview
TABLE type, status
FROM "02-Projects" OR "03-Areas" OR "00-Inbox"
WHERE contains(topics, "laptop-setup")
SORT type ASC, file.name ASC
```

## Journal
```dataview
LIST
FROM "01-Journal"
WHERE contains(topics, "laptop-setup")
SORT date ASC
```
