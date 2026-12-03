# LLMPulse.SDK.Model.FactCheckFindingsResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int** |  | 
**Title** | **string** | What the AI answers say | 
**Topic** | **string** |  | 
**Severity** | **string** |  | 
**Status** | **string** |  | 
**Answers** | **int** | Answers in the window that repeat it | 
**Share** | **decimal** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**Truth** | **string** | What is true, from the brand&#39;s facts | [optional] 
**FixedAt** | **DateTime** | When someone marked the source of the error fixed | [optional] 
**LastSeenAt** | **DateTime** | The latest answer in the window that repeats it | [optional] 
**OwnSite** | **bool** | A page of the brand&#39;s own site states it, so the fix is on that site | [optional] 
**FactId** | **int** | The fact it contradicts (GET /fact_check/facts) | [optional] 
**AppUrl** | **string** | The finding&#39;s page in the app | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

