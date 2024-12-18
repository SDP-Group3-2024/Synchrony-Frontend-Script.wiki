All of the data through a JSON string that is sent to an API Endpoint to be registered in the database.

```typescript
    const apiEndpoint = 'INSERT_API_ENDPOINT';

    const sendLogDataToAPI = async (logData: Record<string, any>) => {
      try {
        const response = await fetch(apiEndpoint, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify(logData),
        });
        if (!response.ok) {
          console.error('Failed to send log data:', response.statusText);
        }
      } catch (error) {
        console.error('Error sending log data:', error);
      }
    };
```

Once the API Endpoint link is setup through the backend through AWS Lambda functions and DynamoDB, the code block above sends the POST request that tries to communicate with the backend to accept the JSON file. This process requires a lot of back and forth to ensure that the parameters of the JSON string fits the set table values of the database, and the database needs to ensure that the correct partition key is set and the Cross-origin resource sharing (CORS) settings are configured properly to ensure any errors are resolved.