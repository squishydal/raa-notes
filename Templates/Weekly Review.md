---
type: weekly
week: <% tp.date.now("YYYY-[W]WW") %>
---
# Weekly Review <% tp.date.now("YYYY-[W]WW") %>

## Journal this week
```dataview
LIST
FROM "01-Journal"
WHERE type = "journal" AND date >= date("<% tp.date.weekday("YYYY-MM-DD", 1) %>") AND date <= date("<% tp.date.weekday("YYYY-MM-DD", 7) %>")
SORT date ASC
```

## Open tasks
```dataview
TASK
FROM "01-Journal"
WHERE !completed
```

## Inbox to process
```dataview
LIST
FROM "00-Inbox"
```

## Reflection
- What got done:
- What is still open:
- New concepts worth their own note:
