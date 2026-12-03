# LLMPulse.SDK.Model.TrackingLocation
Canonical tracking location saved on a project (city, neighborhood or exact point). Coordinates, kind and country_code are fixed after creation. Null when a prompt is country-level.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int** |  | 
**Label** | **string** | Display label unique within the project | 
**Kind** | **string** | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) | 
**Latitude** | **decimal** | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places | 
**Longitude** | **decimal** | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places | 
**RadiusM** | **int** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) | 
**CountryCode** | **string** | ISO 3166-1 alpha-2 country code | 
**Region** | **string** | State, province or region name | 
**City** | **string** | City name | 
**District** | **string** | District or neighborhood name | 
**PostalCode** | **string** | Postal code | 
**Timezone** | **string** | IANA timezone identifier (e.g. Europe/Madrid) | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

