In order to best describe the purposes of the application, here are the breakdowns of the structure of the dataflow and process.

### Sequence Diagram
<img src="https://github.com/user-attachments/assets/522fe368-a42f-4347-ba9b-0638f2f50ac9" width="600" />

The User opens a Synchrony affiliated page, whether that could be a Credit Card application, storefront page, or even Synchrony homepage. The embedded Frontend custom script takes in the User's journey from the first second they land on the page to the last moment before they click off. During each iteration of the User's Journey (button click, user input, checkboxes), the script sends a JSON file to the API Data Endpoint, which is stored using AWS's DynamoDB. This JSON file will then get sent to the Data Analytics React App, which analyzes the data that is sent in and looks for any trends that pops up over time.

### Architecture Diagram
<img src="https://github.com/user-attachments/assets/cf7f0d4b-e982-4e35-b865-94771b03080d" width="1000" />

