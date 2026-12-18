Note: As a general coding convention, I'd recommend using async/await over .then() when working with Promises.

Although both achieve the same thing, async/await + try/catch generally makes asynchronous code easier to read.

---

The value stored in the map is a promise. Is it possible for this promise to reject with an error? If the first request to a URL fails (e.g., due to a temporary loss of Wi-Fi connectivity), subsequent requests will find that the if-condition on line 5 evaluates to `false`, and line 16 will return the same rejected promise.

Could you improve the code so that data is cached only after it has been successfully fetched and decoded?

---
Note: As a general coding convention, I'd recommend using async/await over .then() when working with Promises.

Although both achieve the same thing, async/await + try/catch generally makes asynchronous code easier to read and write.



---
When a callback performs multiple operations or represents a meaningful action, it is a better practice to define it as a named function separately and then assign it as the callback.

- The function name communicates its purpose.
- It makes reading all the code that runs on startup easier.


---
When you have time, please check the Lighthouse Accessibility Scores for both the Show and Episode listing pages **in Snapshot mode** to ensure there are no accessibility issues that need to be addressed.(This is an optional change)

<img width="335" height="349" alt="image" src="https://github.com/user-attachments/assets/7383e9e0-dd55-4d7c-b15a-c6dae681cfde" />

