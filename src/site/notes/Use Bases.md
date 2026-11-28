---
{"dg-publish":true,"permalink":"/use-bases/","dg-note-properties":{"aliases":null,"Tipo":"Tutorial","Stato":null,"Parents":["[[Obsidian]]"],"Children":null,"Siblings":null,"Cover":null,"tags":null}}
---

# [[Use Bases\|Use Bases]]


Show overdue if date is over today

```js
if(due_date < now() && status != "Done", "Overdue", "")

// Use the one below with my configuration
if(Data > now(), Data.relative(), if(Stato != "🟢 Fatto", "OVERDUE", "Done"))
```

## Links

Display a url as the link (🔗) emoji.

```js
html('<a href="' + note.URL + '" target="_blank">🔗</a>')
```
