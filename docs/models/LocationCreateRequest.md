# LLMPulse.SDK.Model.LocationCreateRequest
Save a city as a tracking location, either from a city name query or from explicit coordinates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int** |  | 
**Query** | **string** | City name to resolve when an unambiguous match exists (alternative to latitude and longitude) | [optional] 
**Label** | **string** | Display label unique within the project (required when creating from coordinates; optional override when creating from query) | [optional] 
**Kind** | **string** | Location precision. Only city (~10 km) can be created; defaults to city | [optional] 
**Latitude** | **decimal** | Latitude in decimal degrees (-90 to 90). Required when query is omitted | [optional] 
**Longitude** | **decimal** | Longitude in decimal degrees (-180 to 180). Required when query is omitted | [optional] 
**CountryCode** | **string** | ISO 3166-1 alpha-2 country code (defaults to the project country when creating from coordinates; narrows matches when creating from query) | [optional] 
**Region** | **string** | Optional state, province or region name | [optional] 
**City** | **string** | Optional city name | [optional] 
**District** | **string** | Optional district or neighborhood name (not stored for a city) | [optional] 
**PostalCode** | **string** | Optional postal code (not stored for a city) | [optional] 
**Timezone** | **string** | Optional IANA timezone identifier (e.g. America/New_York) | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

