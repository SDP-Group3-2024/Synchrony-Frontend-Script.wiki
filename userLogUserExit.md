# userLogUserExit Function

This custom React hook logs a user's exit events (such as page unload or visibility change) and sends the data to an API endpoint. It generates a unique session ID for each user if one does not already exist in the `localStorage`.

### Code Implementation

```typescript
import { useEffect } from 'react';
import { v4 as uuidv4 } from 'uuid';

function userLogUserExit() {
  useEffect(() => {
    let session_id = localStorage.getItem('session_id');
    if (!session_id) {
      session_id = uuidv4();
      localStorage.setItem('session_id', session_id);
    }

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

    const logExitEvent = () => {
      const logData = {
        event_type: 'page_exit',
        session_id: session_id,
        url: window.location.href,
        timestamp: new Date().toISOString(),
        page: window.location.pathname,
      };
      console.log('User exit event:', JSON.stringify(logData));
      sendLogDataToAPI(logData);
    };

    const handleBeforeUnload = (event: BeforeUnloadEvent) => {
      logExitEvent();
      event.preventDefault();
      event.returnValue = '';
    };

    const handleVisibilityChange = () => {
      if (document.visibilityState === 'hidden') {
        logExitEvent();
      }
    };

    window.addEventListener('beforeunload', handleBeforeUnload);
    document.addEventListener('visibilitychange', handleVisibilityChange);

    return () => {
      window.removeEventListener('beforeunload', handleBeforeUnload);
      document.removeEventListener('visibilitychange', handleVisibilityChange);
    };
  }, []);
}

export default userLogUserExit;

```

### Script Breakdown

***

* ### [Import Libraries](Import-Libraries)

* ### [Unique User ID (UUID)](Unique-User-ID)

* ### [API Endpoint](API-Endpoint)

* ### [JSON Breakdown](JSON-Breakdown)