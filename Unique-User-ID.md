

```typescript
let session_id = localStorage.getItem('session_id');
    if (!session_id) {
      session_id = uuidv4();
      localStorage.setItem('session_id', session_id);
    }
```