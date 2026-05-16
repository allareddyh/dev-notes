# REST API cheatsheet

## HTTP methods

| Method | Purpose |
|--------|---------|
| `GET` | Read data |
| `POST` | Create data |
| `PUT` / `PATCH` | Update data |
| `DELETE` | Remove data |

## Common status codes

| Code | Meaning |
|------|---------|
| 200 | OK |
| 201 | Created |
| 400 | Bad request |
| 401 | Unauthorized |
| 404 | Not found |
| 429 | Rate limited |
| 500 | Server error |

## Python example (requests)

```python
import requests

response = requests.get(
    "https://api.github.com/users/allareddyh",
    headers={"Accept": "application/vnd.github+json"},
    timeout=10,
)
response.raise_for_status()
data = response.json()
print(data["public_repos"])
```

## JavaScript example (fetch)

```javascript
const res = await fetch("https://api.github.com/users/allareddyh");
const data = await res.json();
console.log(data.public_repos);
```

## Tips

- Always set a **timeout**
- Respect **rate limits** (check response headers)
- Never commit **API keys** — use environment variables
- Read the API docs for required headers and auth
