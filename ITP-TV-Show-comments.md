Note: As a general coding convention, I'd recommend using async/await over .then() when working with Promises.

Although both achieve the same thing, async/await + try/catch generally makes asynchronous code easier to read.

---

`request` is a promise that can reject with an error. However, this condition will always evaluate to `true` for subsequent requests to the same URL.

If the initial request to a given `url` fails (e.g., due to a temporary loss of Wi-Fi connectivity), all subsequent requests to the same `url` will return the same error.

---
When a callback performs multiple operations or represents a meaningful action, it is a better practice to define it as a named function separately and then assign it as the callback.

- The function name communicates its purpose.
- It makes reading all the code that runs on startup easier.
