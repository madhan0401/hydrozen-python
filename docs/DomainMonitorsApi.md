# openapi_client.DomainMonitorsApi

All URIs are relative to *https://app.hydrozen.io/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**domain_names_domain_name_id_delete**](DomainMonitorsApi.md#domain_names_domain_name_id_delete) | **DELETE** /domain-names/{domain_name_id} | Delete domain name monitor
[**domain_names_domain_name_id_get**](DomainMonitorsApi.md#domain_names_domain_name_id_get) | **GET** /domain-names/{domain_name_id} | Retrieve one domain name monitor
[**domain_names_domain_name_id_post**](DomainMonitorsApi.md#domain_names_domain_name_id_post) | **POST** /domain-names/{domain_name_id} | Update domain name monitor
[**domain_names_get**](DomainMonitorsApi.md#domain_names_get) | **GET** /domain-names | Retrieve all domain name monitors
[**domain_names_post**](DomainMonitorsApi.md#domain_names_post) | **POST** /domain-names | Create domain name monitor


# **domain_names_domain_name_id_delete**
> domain_names_domain_name_id_delete(domain_name_id)

Delete domain name monitor

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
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
    api_instance = openapi_client.DomainMonitorsApi(api_client)
    domain_name_id = 56 # int | 

    try:
        # Delete domain name monitor
        api_instance.domain_names_domain_name_id_delete(domain_name_id)
    except Exception as e:
        print("Exception when calling DomainMonitorsApi->domain_names_domain_name_id_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_name_id** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Domain monitor deleted successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **domain_names_domain_name_id_get**
> DomainNamesDomainNameIdGet200Response domain_names_domain_name_id_get(domain_name_id)

Retrieve one domain name monitor

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.domain_names_domain_name_id_get200_response import DomainNamesDomainNameIdGet200Response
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
    api_instance = openapi_client.DomainMonitorsApi(api_client)
    domain_name_id = 56 # int | 

    try:
        # Retrieve one domain name monitor
        api_response = api_instance.domain_names_domain_name_id_get(domain_name_id)
        print("The response of DomainMonitorsApi->domain_names_domain_name_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainMonitorsApi->domain_names_domain_name_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_name_id** | **int**|  | 

### Return type

[**DomainNamesDomainNameIdGet200Response**](DomainNamesDomainNameIdGet200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Domain monitor details |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **domain_names_domain_name_id_post**
> MonitorsPost201Response domain_names_domain_name_id_post(domain_name_id, name=name, target=target, project_id=project_id, whois_notifications=whois_notifications, whois_notifications_timing=whois_notifications_timing, ssl_notifications=ssl_notifications, ssl_notifications_timing=ssl_notifications_timing, is_enabled=is_enabled)

Update domain name monitor

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.monitors_post201_response import MonitorsPost201Response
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
    api_instance = openapi_client.DomainMonitorsApi(api_client)
    domain_name_id = 56 # int | 
    name = 'name_example' # str |  (optional)
    target = 'target_example' # str |  (optional)
    project_id = 56 # int |  (optional)
    whois_notifications = [56] # List[int] |  (optional)
    whois_notifications_timing = 56 # int |  (optional)
    ssl_notifications = [56] # List[int] |  (optional)
    ssl_notifications_timing = 56 # int |  (optional)
    is_enabled = True # bool |  (optional)

    try:
        # Update domain name monitor
        api_response = api_instance.domain_names_domain_name_id_post(domain_name_id, name=name, target=target, project_id=project_id, whois_notifications=whois_notifications, whois_notifications_timing=whois_notifications_timing, ssl_notifications=ssl_notifications, ssl_notifications_timing=ssl_notifications_timing, is_enabled=is_enabled)
        print("The response of DomainMonitorsApi->domain_names_domain_name_id_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainMonitorsApi->domain_names_domain_name_id_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_name_id** | **int**|  | 
 **name** | **str**|  | [optional] 
 **target** | **str**|  | [optional] 
 **project_id** | **int**|  | [optional] 
 **whois_notifications** | [**List[int]**](int.md)|  | [optional] 
 **whois_notifications_timing** | **int**|  | [optional] 
 **ssl_notifications** | [**List[int]**](int.md)|  | [optional] 
 **ssl_notifications_timing** | **int**|  | [optional] 
 **is_enabled** | **bool**|  | [optional] 

### Return type

[**MonitorsPost201Response**](MonitorsPost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Domain monitor updated |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **domain_names_get**
> DomainNamesGet200Response domain_names_get(page=page, results_per_page=results_per_page)

Retrieve all domain name monitors

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.domain_names_get200_response import DomainNamesGet200Response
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
    api_instance = openapi_client.DomainMonitorsApi(api_client)
    page = 56 # int |  (optional)
    results_per_page = 56 # int |  (optional)

    try:
        # Retrieve all domain name monitors
        api_response = api_instance.domain_names_get(page=page, results_per_page=results_per_page)
        print("The response of DomainMonitorsApi->domain_names_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainMonitorsApi->domain_names_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] 
 **results_per_page** | **int**|  | [optional] 

### Return type

[**DomainNamesGet200Response**](DomainNamesGet200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of domain monitors |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **domain_names_post**
> MonitorsPost201Response domain_names_post(name, target, project_id=project_id, whois_notifications=whois_notifications, whois_notifications_timing=whois_notifications_timing, ssl_notifications=ssl_notifications, ssl_notifications_timing=ssl_notifications_timing, is_enabled=is_enabled)

Create domain name monitor

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.monitors_post201_response import MonitorsPost201Response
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
    api_instance = openapi_client.DomainMonitorsApi(api_client)
    name = 'name_example' # str | 
    target = 'target_example' # str | 
    project_id = 56 # int |  (optional)
    whois_notifications = [56] # List[int] |  (optional)
    whois_notifications_timing = 56 # int |  (optional)
    ssl_notifications = [56] # List[int] |  (optional)
    ssl_notifications_timing = 56 # int |  (optional)
    is_enabled = True # bool |  (optional)

    try:
        # Create domain name monitor
        api_response = api_instance.domain_names_post(name, target, project_id=project_id, whois_notifications=whois_notifications, whois_notifications_timing=whois_notifications_timing, ssl_notifications=ssl_notifications, ssl_notifications_timing=ssl_notifications_timing, is_enabled=is_enabled)
        print("The response of DomainMonitorsApi->domain_names_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainMonitorsApi->domain_names_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 
 **target** | **str**|  | 
 **project_id** | **int**|  | [optional] 
 **whois_notifications** | [**List[int]**](int.md)|  | [optional] 
 **whois_notifications_timing** | **int**|  | [optional] 
 **ssl_notifications** | [**List[int]**](int.md)|  | [optional] 
 **ssl_notifications_timing** | **int**|  | [optional] 
 **is_enabled** | **bool**|  | [optional] 

### Return type

[**MonitorsPost201Response**](MonitorsPost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Domain monitor created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

