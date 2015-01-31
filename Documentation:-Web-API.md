# Web API

All of the visualizations and web pages on the Topical Guide use AJAX calls to retrieve data from the server.  Data is accessed through the Web API. This framework allows for flexible data retrieval.

### URL

For publicly available data, a GET request to the following URL is used:

    https://<domain>/api?<query parts>

For private data, a POST request to the following URL is used:

    https://<domain>/user_api

### Example
