# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```

**`useEffect` lets a React component run side-effect code after the component renders. A side effect is something like fetching data, setting up an event listener, or syncing something outside of React. The dependency array controls when the effect runs. `useEffect(sideEffect);` runs after every render, `useEffect(sideEffect, []);` runs only once when the component first mounts, and `useEffect(sideEffect, [currentUser]);` runs when the component first mounts and again whenever currentUser changes.**

---

## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

useEffect(loadData, []);
```

**The problem is that the function passed directly into useEffect should not be an async function. An async function automatically returns a Promise, but React expects the effect function to either return nothing or return a cleanup function. The correct workaround is to define an async function inside the useEffect and then call it. Also, the example has a naming issue because loadData calls itself, which would cause an infinite recursive call.**

---

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**The `refetch-after-write pattern` means that after we change data with a POST, PATCH, or DELETE request, we fetch the full updated list again from the server. This keeps the frontend state matched with the real database state. We do this instead of manually editing the state array because the server might change, validate, sort, or return the data differently than we expect. Refetching is safer because the UI shows the true version of the data stored in the database.**

---

## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

(b) What does the Vite proxy do, and how does it solve that problem?

(c) Why don't we need the proxy in production?

**If I write `fetch('/api/entries')` in React without a proxy, the request goes to the same origin as the frontend, which is `http://localhost:5173/api/entries`. The problem is that the Express server is actually running on `http://localhost:8080`, so the request would not hit the correct server by default. The Vite proxy forwards requests that start with /api from the frontend dev server to the Express backend server. In production, we do not need the proxy because Express serves the built React app and the API from the same origin.**

---

## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
  const [query, setQuery] = useState("");
  const [posts, setPosts] = useState([]);
  const [count, setCount] = useState(0);

  // Bug is here
  useEffect(() => {
    const load = async () => {
      if (!query) return;
      const { data } = await searchPosts(query);
      setPosts(data);
    };
    load();
  });

  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>
        Clicked {count} times
      </button>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={() => {}}>Search</button>
      <PostList posts={posts} />
    </>
  );
};
```

**The bug is that the useEffect does not have a dependency array. Because of that, the effect runs after every render, even if the search query did not change. For example, clicking the count button updates count, which causes a re-render, and then the fetch runs again even though query is the same. To fix it, I would add `[query]` as the dependency array so the effect only runs when the search query changes.**

---
