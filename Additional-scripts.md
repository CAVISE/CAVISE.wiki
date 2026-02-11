## Artery development

You may only need to collect **Artery** locally for syntax highlighting to work correctly.
To do this, run these commands:

```bash
source configure.sh
cd artery/
source ./tools/setup/configure.sh
./tools/setup/build.py -b -c --config Debug --link
```

## Scenario Manager
                                    
This panel is designed for sending API requests and displaying the responses. It consists of several key components:

1. Input Fields
    API URL: Enter the URL for the request. This field supports multi-line input.
    Headers: Enter the headers for your API request in JSON format (e.g., {"Content-Type": "application/json"}). This field supports multi-line input.
    Data: Enter the request body data in JSON format (e.g., {"key": "value"}). This field supports multi-line input.

2. Send Button
    Send!: After filling in all the fields, click this button to send a POST request with the entered data.

3. Response Output
    Response: After sending the request, the result will be displayed in this field as a formatted JSON response from the server.

