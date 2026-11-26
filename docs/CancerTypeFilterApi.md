# \CancerTypeFilterApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_cancer_type_filter**](CancerTypeFilterApi.md#create_cancer_type_filter) | **POST** /api/v1/cancer_type_filters | Create a cancer type filter
[**delete_cancer_type_filter**](CancerTypeFilterApi.md#delete_cancer_type_filter) | **DELETE** /api/v1/cancer_type_filters/{filter_id} | Delete a cancer type filter
[**get_cancer_type_filter**](CancerTypeFilterApi.md#get_cancer_type_filter) | **GET** /api/v1/cancer_type_filters/{filter_id} | Get a single cancer type filter
[**get_cancer_type_filters**](CancerTypeFilterApi.md#get_cancer_type_filters) | **GET** /api/v1/cancer_type_filters | Get all cancer type filters
[**update_cancer_type_filter**](CancerTypeFilterApi.md#update_cancer_type_filter) | **PUT** /api/v1/cancer_type_filters/{filter_id} | Replace a cancer type filter



## create_cancer_type_filter

> models::CreateCancerTypeFilter201Response create_cancer_type_filter(create_cancer_type_filter_request)
Create a cancer type filter

Creates a cancer type filter. The level is derived from the parent.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_cancer_type_filter_request** | [**CreateCancerTypeFilterRequest**](CreateCancerTypeFilterRequest.md) |  | [required] |

### Return type

[**models::CreateCancerTypeFilter201Response**](createCancerTypeFilter_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_cancer_type_filter

> models::DeleteApplications200Response delete_cancer_type_filter(filter_id)
Delete a cancer type filter

Deletes the filter and all of its descendants.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**filter_id** | **String** |  | [required] |

### Return type

[**models::DeleteApplications200Response**](delete_applications_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cancer_type_filter

> models::GetCancerTypeFilter200Response get_cancer_type_filter(filter_id)
Get a single cancer type filter

Returns a single cancer type filter with its children by filter_id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**filter_id** | **String** | Filter ID (e.g., 0_0, 0_0_2_59) | [required] |

### Return type

[**models::GetCancerTypeFilter200Response**](getCancerTypeFilter_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cancer_type_filters

> models::GetCancerTypeFilters200Response get_cancer_type_filters(parent_id, level)
Get all cancer type filters

Returns a hierarchical tree of cancer type filters

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**parent_id** | Option<**i32**> | Filter by parent ID |  |
**level** | Option<**i32**> | Filter by hierarchy level |  |

### Return type

[**models::GetCancerTypeFilters200Response**](getCancerTypeFilters_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_cancer_type_filter

> models::CreateCancerTypeFilter201Response update_cancer_type_filter(filter_id, update_cancer_type_filter_request)
Replace a cancer type filter

Replaces all editable fields. Changing parent_id re-derives the level of the filter and its descendants.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**filter_id** | **String** |  | [required] |
**update_cancer_type_filter_request** | [**UpdateCancerTypeFilterRequest**](UpdateCancerTypeFilterRequest.md) |  | [required] |

### Return type

[**models::CreateCancerTypeFilter201Response**](createCancerTypeFilter_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

