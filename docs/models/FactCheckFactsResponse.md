# LLMPulse.SDK.Model.FactCheckFactsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int** |  | 
**Enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**Total** | **int** |  | 
**Data** | [**List&lt;FactCheckFact&gt;**](FactCheckFact.md) |  | 
**FactSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**Filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] 
**MaxFacts** | **int** | The most facts that can be active at once | [optional] 
**FactsStatus** | **string** | idle, building, ready or failed, as in GET /fact_check/summary; null while Fact Check is off and for a fact sheet | [optional] 
**FactsRefreshedAt** | **DateTime** |  | [optional] 
**RequestId** | **string** |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

