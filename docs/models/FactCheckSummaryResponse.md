# LLMPulse.SDK.Model.FactCheckSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int** |  | 
**Enabled** | **bool** | Fact Check is on for the project. When false every count is zero. | 
**From** | **DateOnly** |  | 
**To** | **DateOnly** |  | 
**AnswersChecked** | **int** | Answers checked in the window | 
**Findings** | [**FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  | 
**AccuracySeries** | [**List&lt;FactCheckSeriesPoint&gt;**](FactCheckSeriesPoint.md) | Accuracy per tracking period, only for periods with checked answers | 
**FactSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**Model** | **string** | The AI model the counts are narrowed to, or null for all | [optional] 
**FactsStatus** | **string** | The read of the brand&#39;s site: idle before the first read, building while it runs, ready once read, failed when the last read failed; null while Fact Check is off and for a fact sheet | [optional] 
**FactsRefreshedAt** | **DateTime** |  | [optional] 
**FirstResultsAt** | **DateTime** | When the first check against the website finished. Null until then, and for a fact sheet. | [optional] 
**FirstCheck** | [**FactCheckSummaryResponseFirstCheck**](FactCheckSummaryResponseFirstCheck.md) |  | [optional] 
**AnswersWithError** | **int** | Checked answers holding at least one confirmed error | [optional] 
**Accuracy** | **decimal** | Percentage of checked answers with no confirmed error, 0 to 100. Null until an answer was checked. | 
**AnswersWaiting** | **int** | Answers queued for a check, project-wide | [optional] 
**FindingsVerifying** | **int** | Findings waiting for the second pass against the live site, project-wide | [optional] 
**PagesStatingErrors** | **int** | Cited pages that state a confirmed error seen in the window | [optional] 
**Granularity** | **string** | The tracking period of accuracy_series: day, week or month, from the account tracking cadence; null while Fact Check is off | [optional] 
**AppUrl** | **string** | The Fact Check page in the app | [optional] 
**RequestId** | **string** |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

