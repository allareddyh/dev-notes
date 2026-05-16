# JavaScript quick reference

## Variables

```javascript
const name = "Hemanth"; // cannot reassign
let count = 0;          // block-scoped, reassignable
```

## Functions

```javascript
function greet(name) {
  return `Hello, ${name}`;
}

const add = (a, b) => a + b;
```

## Arrays

```javascript
const nums = [1, 2, 3];
nums.map((n) => n * 2);       // [2, 4, 6]
nums.filter((n) => n > 1);    // [2, 3]
nums.reduce((sum, n) => sum + n, 0); // 6
```

## Async / await

```javascript
async function loadUser() {
  try {
    const res = await fetch("/api/user");
    if (!res.ok) throw new Error(res.statusText);
    return await res.json();
  } catch (err) {
    console.error("Failed:", err.message);
  }
}
```

## Destructuring

```javascript
const { name, bio } = user;
const [first, ...rest] = items;
```

## DOM (browser)

```javascript
document.querySelector("#btn").addEventListener("click", () => {
  console.log("clicked");
});
```
