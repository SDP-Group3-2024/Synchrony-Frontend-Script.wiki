One important feature while crafting the frontend script is revolving around finding a resourceful way to parse through the User's Journey, especially on the server side. Since it was expected that we would be using cloud infrastructure, we figured with a given database it would be important to separate these User Journey's by `session_id`; where a given user can have multiple `session_id`.

```typescript
let session_id = localStorage.getItem('session_id');
    if (!session_id) {
      session_id = uuidv4();
      localStorage.setItem('session_id', session_id);
    }
```

The 2 important parts in this code portion is that the script looks into the `localStorage` of the device and checks if there is a given `session_id` that exists and if it doesn't, it generates a random unique one using the `uuidv4` function.

Each `session_id` is designed to be unique for every instance because it helps tie the User Journey to each unique journey and is put as the primary partition key for the JSON file that will be sent to the backend.