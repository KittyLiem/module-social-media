# SocialmediasApi

All URIs are relative to *https://virtserver.swaggerhub.com/alvant/socialmediaapi/1.0.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createSocialMedia**](SocialmediasApi.md#createSocialMedia) | **POST** /socialmedias | Create a social media link
[**deleteS**](SocialmediasApi.md#deleteS) | **DELETE** /socialmedias/{id} | Delete a social media by id
[**getAllSocialMedias**](SocialmediasApi.md#getAllSocialMedias) | **GET** /socialmedias | Get all socialmedias
[**getSocialMedia**](SocialmediasApi.md#getSocialMedia) | **GET** /socialmedias/{id} | Get social media by id
[**updateSocialMedia**](SocialmediasApi.md#updateSocialMedia) | **PUT** /socialmedias/{id} | Update a socialmedia information

<a name="createSocialMedia"></a>
# **createSocialMedia**
> SocialMedia createSocialMedia(body)

Create a social media link

Create a social media link

### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.SocialmediasApi;


SocialmediasApi apiInstance = new SocialmediasApi();
SocialMediaRequest body = new SocialMediaRequest(); // SocialMediaRequest | create a socialmedia link
try {
    SocialMedia result = apiInstance.createSocialMedia(body);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling SocialmediasApi#createSocialMedia");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**SocialMediaRequest**](SocialMediaRequest.md)| create a socialmedia link |

### Return type

[**SocialMedia**](SocialMedia.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteS"></a>
# **deleteS**
> deleteS(id)

Delete a social media by id

Delete a social media   by id

### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.SocialmediasApi;


SocialmediasApi apiInstance = new SocialmediasApi();
Long id = 789L; // Long | 
try {
    apiInstance.deleteS(id);
} catch (ApiException e) {
    System.err.println("Exception when calling SocialmediasApi#deleteS");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Long**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

<a name="getAllSocialMedias"></a>
# **getAllSocialMedias**
> List&lt;SocialMedia&gt; getAllSocialMedias()

Get all socialmedias

Get all socialmedias

### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.SocialmediasApi;


SocialmediasApi apiInstance = new SocialmediasApi();
try {
    List<SocialMedia> result = apiInstance.getAllSocialMedias();
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling SocialmediasApi#getAllSocialMedias");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**List&lt;SocialMedia&gt;**](SocialMedia.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSocialMedia"></a>
# **getSocialMedia**
> List&lt;SocialMedia&gt; getSocialMedia(id)

Get social media by id

Get social media by id

### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.SocialmediasApi;


SocialmediasApi apiInstance = new SocialmediasApi();
Long id = 789L; // Long | 
try {
    List<SocialMedia> result = apiInstance.getSocialMedia(id);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling SocialmediasApi#getSocialMedia");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Long**|  |

### Return type

[**List&lt;SocialMedia&gt;**](SocialMedia.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateSocialMedia"></a>
# **updateSocialMedia**
> SocialMedia updateSocialMedia(id)

Update a socialmedia information

Update socialmedia information using id

### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.SocialmediasApi;


SocialmediasApi apiInstance = new SocialmediasApi();
Long id = 789L; // Long | 
try {
    SocialMedia result = apiInstance.updateSocialMedia(id);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling SocialmediasApi#updateSocialMedia");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Long**|  |

### Return type

[**SocialMedia**](SocialMedia.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

