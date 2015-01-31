# Web API
All of the visualizations and web pages on the Topical Guide use AJAX calls to retrieve data from the server.  Data is accessed through the Web API. This framework allows for flexible data retrieval.

## URL
For publicly available data, a GET request to the following URL is used:

    https://<domain>/api?<query parts>

For private data, a POST request to the following URL is used:

    https://<domain>/user_api

## Normalization
As a courtesy we ask that all GET requests to the API are normalized to take advantage of cashing.  If you're building on top of our web framework then this is done for you when the `submitQueryByHash` function is used.

## Formats
Requests to the above URLs will yield a JSON string specifying the requested information.
Currently, there are no other available formats at this time, but XML could be supported at a later date.

## Example
Each part, or CGI Parameter, of the query specifies what data to collect. In some cases the key:value pairs will specify constraints on some of the desired attributes.

Lets examine the following request:

    https://localhost:8000/api?datasets=*&dataset_attr=metadata,metrics&analyses=*&analysis_attr=metadata,metrics

The datasets=* query asks to query over all datasets, optionally the user could specify the URL friendly name of the dataset to restrict the query to a single dataset or a comma separated list of dataset names for multiple datasets.  This is useful for gathering the names of available datasets.  The dataset_attr key specifies what information for each dataset should be gathered; the values metadata and metrics will return the available metadata and metrics for each dataset.  The same rules apply for analyses.

Example Output in the form of a JSON string:

    {
        "datasets": {
            "state_of_the_union": {
                "metrics": {
                    "Document Count": 223.0
                }, 
                "analyses": {
                    "lda100topics": {
                        "metrics": {
                            "Token Count": 552564.0, 
                            "Stopword Count": 0.0, 
                            "Excluded Word Count": 0.0, 
                            "Entropy": 6.638011436412113, 
                            "Type Count": 117144.0
                        }, 
                        "metadata": {
                            "num_topics": 100, 
                            "num_iterations": 10, 
                            "readable_name": "LDA with 100 Topics", 
                            "optimize_interval": 10, 
                            "token_regex": "(([^\\W])+([-'\u2019,])?)+([^\\W])+", 
                            "description": "Mallet LDA with 100 topics."
                        }
                    }
                }, 
                "metadata": {
                    "source": "WikiSource", 
                    "readable_name": "State of the Union", 
                    "description": "This dataset consists of State of the Union messages delivered by the U.S. President to Congress as mandated by the Constitution for the years 1790-2010.", 
                }
            }
        }
    }

## Other Options
The available keys and associated values are as follows:

### datasets
Takes a comma separated list of dataset names or '*' for all datasets.

### analyses
Takes a comma separated list of analysis names or '*' for all analyses.

### topics
Takes a comma separated list of **integers** identifying the topics or '*' for all topics. Note that the integers are required to start at zero (0).

### documents
Takes a comma separated list of document file names or '*' for all documents.  There are limits to the number of documents that can be retrieved since many datasets may have large amounts of documents.

### words
Takes a comma separated list of words or '*' for all words.  This key can allow for the retrieval of word counts, but is used in the context of a topic or document (not across the entire corpus).

### dataset_attr
Takes a comma separated list of attributes. The allowed attributes include metadata, metrics, document_count, and analysis_count.

