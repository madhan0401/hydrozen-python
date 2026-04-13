# openapi_client.StatusPageStatisticsApi

All URIs are relative to *https://app.hydrozen.io/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_status_page_statistics**](StatusPageStatisticsApi.md#get_status_page_statistics) | **GET** /statistics/{status_page_id} | Retrieve status page statistics


# **get_status_page_statistics**
> GetStatusPageStatistics200Response get_status_page_statistics(status_page_id, start_date, end_date, type=type, country_code=country_code, utm_source=utm_source, utm_medium=utm_medium)

Retrieve status page statistics

Returns analytics data for a specific status page based on date range and filters.

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.get_status_page_statistics200_response import GetStatusPageStatistics200Response
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://app.hydrozen.io/api
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://app.hydrozen.io/api"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API Key): bearerAuth
configuration = openapi_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.StatusPageStatisticsApi(api_client)
    status_page_id = 56 # int | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    type = 'type_example' # str |  (optional)
    country_code = 'country_code_example' # str |  (optional)
    utm_source = 'utm_source_example' # str |  (optional)
    utm_medium = 'utm_medium_example' # str |  (optional)

    try:
        # Retrieve status page statistics
        api_response = api_instance.get_status_page_statistics(status_page_id, start_date, end_date, type=type, country_code=country_code, utm_source=utm_source, utm_medium=utm_medium)
        print("The response of StatusPageStatisticsApi->get_status_page_statistics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StatusPageStatisticsApi->get_status_page_statistics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status_page_id** | **int**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **type** | **str**|  | [optional] 
 **country_code** | **str**|  | [optional] 
 **utm_source** | **str**|  | [optional] 
 **utm_medium** | **str**|  | [optional] 

### Return type

[**GetStatusPageStatistics200Response**](GetStatusPageStatistics200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Status page statistics data |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

