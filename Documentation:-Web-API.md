# Web API

All of the visualizations and web pages on the Topical Guide use AJAX calls to retrieve data from the server.  Data is accessed through the Web API. This framework allows for flexible data retrieval.

### URL

For publicly available data, a GET request to the following URL is used:

    https://<domain>/api?<query parts>

For private data, a POST request to the following URL is used:

    https://<domain>/user_api

### Formats

Requests to the above URLs will yield a JSON string specifying the requested information.
Currently, there are no other available formats at this time, but XML could be supported at a later date.

### Example

Each part, or CGI Parameter, of the query specifies what data to collect. In some cases the key:value pairs will specify constraints on some of the desired attributes.

Lets examine the following request:

    https://localhost:8000/api?datasets=*&dataset_attr=metadata,metrics&analyses=*&analysis_attr=metadata,metrics

The datasets=* query asks to query over all datasets, optionally the user could specify the URL friendly name of the dataset to restrict the query to a single dataset or a comma separated list of dataset names for multiple datasets.  This is useful for gathering the names of available datasets.  The dataset_attr key specifies what information for each dataset should be gathered; the values metadata and metrics will return the available metadata and metrics for each dataset.  The same rules apply for analyses.

Example Output in the form of a JSON string:
    Coming Soon

### Other Options

The available keys and associated values are as follows:

##### Hi

