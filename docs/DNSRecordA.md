# DNSRecordA


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | [optional] 
**ip** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.dns_record_a import DNSRecordA

# TODO update the JSON string below
json = "{}"
# create an instance of DNSRecordA from a JSON string
dns_record_a_instance = DNSRecordA.from_json(json)
# print the JSON string representation of the object
print(DNSRecordA.to_json())

# convert the object into a dict
dns_record_a_dict = dns_record_a_instance.to_dict()
# create an instance of DNSRecordA from a dict
dns_record_a_from_dict = DNSRecordA.from_dict(dns_record_a_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


