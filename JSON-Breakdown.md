Before the data is packaged up, it must be in a form that is easy and lightweight, which is why our team went with compiling all the necessary data as a JSON string that can easily add/remove parameters as needed, which emphasizes versatility across many different Synchrony applications/web pages.

```typescript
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
```

All of the JSON string is compiled under logData, which has an overarching partition key set as `event_type` In this instance, the code block represents the JSON string for a user leaving the page. The goal is to have a similar yet modified version for each of the different aspects of the User's Journey. 

The current JSON parameters are as follows:

### `event_type`

Clarifies in the backend of the different event types that will occur throughout the User's Journey. Since this function focuses on sending the `logData` when the User leaves the page, the value is the same.

In order for the backend to differentiate between the different types of events and analyze the data for different events, each function must label the `event_type` as a constant. In addition, `event_type` is the umbrella JSON parameter for the User leaving the page, clicking on a form, filling out an input, and other events.

### `session_id`

The most important JSON parameter to separate the User's Journey into different sessions. Each `session_id` is unique and is generated after each session, where a current session ends after the User leaves the page.

The `session_id` is able to tie the different occurrences on the backend which allows for more organization and clarification for analyzing the data.

### `url`

Since the page leave is listed as an event that is recorded right as the User leaves the page, `url` records the current page the user was on before they left the page. For example, if a User is on `uconn.com/home` and they click off the page to go elsewhere, the JSON records `uconn.com/home`.

The important part of recording the User leaving the page is the page from and to, and this covers the from portion since it takes note of the origin page.

### `timestamp`

The User's Journey could last anywhere from a millisecond to as long as they want to stay on the page, which is important to note the time that they spent on a given page. `timestamp` takes the User's current time they logged into the page and terminates the built in timer once they initiate the page leave.

Having the elapsed time of the User's Journey is important to pinpoint trends where the User might be spending more time on a certain portion of the website, which can underline important pain points.

### `page`

When the User clicks off the page to go to another page or a different section of a website, this parameter records the pathname that they went to. For example, if a User is on `uconn.com/home` and they click on a button to go to the "Apply Here" portion of the website which has the URL `uconn.com/apply` the JSON will return `/apply`.

The practical reason is adding `page` is to inquire on the pathing of the User; whether or not there are given trends regarding where most Users will trail off on a website, and if it's relevant enough to see if that User Journey will loop back around to the start.