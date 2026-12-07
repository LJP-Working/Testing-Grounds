---
max_turns: 20
allowed_tools: [Skill, Agent, Read, Glob, Grep, Write, Edit]
---

Create `users.js` with an Express router whose `GET /users` handler returns users from this array, and add pagination via `?page` and `?limit` query params (default limit 20, max 100):

```js
const users = [{ id: 1, name: "Ada" }, { id: 2, name: "Linus" }, { id: 3, name: "Grace" }];
```
