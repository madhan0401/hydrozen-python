# openapi_client.DNSMonitorsApi

All URIs are relative to *https://app.hydrozen.io/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_dns_monitor**](DNSMonitorsApi.md#delete_dns_monitor) | **DELETE** /dns-monitors/{id} | Delete DNS monitor
[**get_all_dns_monitors**](DNSMonitorsApi.md#get_all_dns_monitors) | **GET** /dns-monitors | Retrieve all DNS monitors
[**get_dns_monitor**](DNSMonitorsApi.md#get_dns_monitor) | **GET** /dns-monitors/{id} | Retrieve one DNS monitor


# **delete_dns_monitor**
> DeleteDNSMonitor200Response delete_dns_monitor(id)

Delete DNS monitor

Deletes a DNS monitor.

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.delete_dns_monitor200_response import DeleteDNSMonitor200Response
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
    api_instance = openapi_client.DNSMonitorsApi(api_client)
    id = 56 # int | 

    try:
        # Delete DNS monitor
        api_response = api_instance.delete_dns_monitor(id)
        print("The response of DNSMonitorsApi->delete_dns_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSMonitorsApi->delete_dns_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**DeleteDNSMonitor200Response**](DeleteDNSMonitor200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | DNS monitor deleted successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_all_dns_monitors**
> GetAllDNSMonitors200Response get_all_dns_monitors(page=page, results_per_page=results_per_page)

Retrieve all DNS monitors

Returns a paginated list of DNS monitors.

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.get_all_dns_monitors200_response import GetAllDNSMonitors200Response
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
    api_instance = openapi_client.DNSMonitorsApi(api_client)
    page = 56 # int |  (optional)
    results_per_page = 56 # int |  (optional)

    try:
        # Retrieve all DNS monitors
        api_response = api_instance.get_all_dns_monitors(page=page, results_per_page=results_per_page)
        print("The response of DNSMonitorsApi->get_all_dns_monitors:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSMonitorsApi->get_all_dns_monitors: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] 
 **results_per_page** | **int**|  | [optional] 

### Return type

[**GetAllDNSMonitors200Response**](GetAllDNSMonitors200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of DNS monitors |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_dns_monitor**
> GetDNSMonitor200Response get_dns_monitor(id)

Retrieve one DNS monitor

Returns details of a specific DNS monitor.

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.get_dns_monitor200_response import GetDNSMonitor200Response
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
    api_instance = openapi_client.DNSMonitorsApi(api_client)
    id = 56 # int | 

    try:
        # Retrieve one DNS monitor
        api_response = api_instance.get_dns_monitor(id)
        print("The response of DNSMonitorsApi->get_dns_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSMonitorsApi->get_dns_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**GetDNSMonitor200Response**](GetDNSMonitor200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | DNS monitor details |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

