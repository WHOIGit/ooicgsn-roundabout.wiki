## Using the Roundabout REST API

### Current Version: v1

The RDB Rest API is versioned, all requests to the API follow this structure:
`https://your-rdb-domain.com/api/v1/`

### Schema

All API access is over HTTPS, and all data is sent and received as JSON.

### Authorization

There are two ways to authenticate to the RDB API. 
1. Basic authentication using your username/password. This is generally useful for browsing the API via web browser, and is not recommended for production use.
2. Token authentication. All registered RDB users can get a Token to access the API. You can access this token through your user profile in the RDB web site, or by making a direct request to the server. The API will return a JSON response with your token when valid `username` and `password` fields are POSTed to this endpoint using form data or JSON:
`https://your-rdb-domain.com/api/v1/api-token-auth/`

### Root endpoint
You can issue a GET request to the root endpoint to get links to all the resource endpints that the API supports:

`$ curl https://your-rdb-domain.com/api/v1/`