# LLMPulse.SDK.Model.FactCheckFindingResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int** |  | 
**Title** | **string** | What the AI answers say | 
**Topic** | **string** |  | 
**Severity** | **string** |  | 
**Status** | **string** |  | 
**ProjectId** | **int** |  | 
**Answers** | **int** | Answers in the window that repeat it | 
**Share** | **decimal** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**Models** | [**List&lt;FactCheckFindingResponseAllOfModels&gt;**](FactCheckFindingResponseAllOfModels.md) | Answers that repeat it per AI model, all time | 
**Examples** | [**List&lt;FactCheckFindingResponseAllOfExamples&gt;**](FactCheckFindingResponseAllOfExamples.md) | The latest answers that repeat it, all time (at most 5) | 
**Pages** | [**List&lt;FactCheckFindingResponseAllOfPages&gt;**](FactCheckFindingResponseAllOfPages.md) | Cited pages that state the error | 
**Series** | [**List&lt;FactCheckSeriesPoint&gt;**](FactCheckSeriesPoint.md) | Share of the answers checked that repeat it, per tracking period | 
**Truth** | **string** | What is true, from the brand&#39;s facts | [optional] 
**FixedAt** | **DateTime** | When someone marked the source of the error fixed | [optional] 
**FactSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**From** | **DateOnly** |  | [optional] 
**To** | **DateOnly** |  | [optional] 
**Explanation** | **string** | Why the claim is wrong | [optional] 
**EvidenceQuote** | **string** | What the brand&#39;s site says | [optional] 
**EvidenceUrl** | **string** |  | [optional] 
**Outdated** | **bool** | The claim was true once; the site has since changed | [optional] 
**FirstSeenAt** | **DateTime** |  | [optional] 
**LastSeenAt** | **DateTime** |  | [optional] 
**OwnSite** | **bool** | A page of the brand&#39;s own site states it | [optional] 
**Fact** | [**FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional] 
**PagesChecked** | **bool** | False while the cited pages are still being read | [optional] 
**Granularity** | **string** | The tracking period of series: day, week or month; null for a not_error finding | [optional] 
**FixImpact** | [**FactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md) |  | [optional] 
**AppUrl** | **string** |  | [optional] 
**RequestId** | **string** |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

