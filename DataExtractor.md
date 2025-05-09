Key Features
Initialization:

The DataExtractor is initialized with the URL of the LLM service endpoint.
Method: extract_data:

Sends the transcribed text to the LLM service.
Parses the JSON response and returns structured data.
Error Handling:

Raises a ValueError if the input text is empty.
Raises an HTTPError if the request to the LLM service fails.