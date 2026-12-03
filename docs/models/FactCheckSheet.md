# LLMPulse.SDK.Model.FactCheckSheet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int** | Pass it as fact_sheet_id to the other Fact Check endpoints | 
**Name** | **string** |  | 
**Status** | **string** | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results | 
**ChecksFrom** | **DateOnly** | It checks answers from this day | 
**Facts** | **int** | Accepted facts it checks answers against | 
**AnswersChecked** | **int** | Answers it checked to date | 
**Errors** | **int** | Its confirmed errors | 
**Period** | **string** | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional] 
**ChecksUntil** | **DateOnly** | The last day it checks answers, or null to check until another fact sheet replaces it | [optional] 
**Collection** | [**FactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional] 
**CreatedAt** | **DateTime** |  | [optional] 
**AppUrl** | **string** | The fact sheet&#39;s results in the app | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

