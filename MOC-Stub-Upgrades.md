---
type: moc
topic: stub-upgrades
---
# MOC: Stub Upgrades

Upgrading the stub templates (`stubng`, `stubjs-browser`, `stubphp`, `zaplate`, `php-xdebug`, `codeconv-php`, `stubgo`) to newer runtimes: Angular 22 / Node 26, PHP 8.x, Go.

## Notes
```dataview
TABLE type, status
FROM "02-Projects" OR "03-Areas" OR "00-Inbox"
WHERE contains(topics, "stub-upgrades")
SORT type ASC, file.name ASC
```

## Journal
```dataview
LIST
FROM "01-Journal"
WHERE contains(topics, "stub-upgrades")
SORT date ASC
```
