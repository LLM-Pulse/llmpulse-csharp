# LLMPulse.SDK.Model.FactCheckFindingResponseAllOfFact
The fact it contradicts; null when the finding has none

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int** |  | 
**Statement** | **string** |  | 
**Topic** | **string** |  | 
**Status** | **string** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding&#39;s fact may also be superseded or rejected | 
**Origin** | **string** | site or verification: read from the brand&#39;s website; customer_choice, customer_edit, manual: set by the brand&#39;s team | 
**Team** | **bool** | Set by the brand&#39;s team rather than read from the site | 
**Period** | **string** | The period a fact sheet&#39;s figure covers; null for a fact that is simply true now and for every fact read from the website | [optional] 
**SourceUrl** | **string** |  | [optional] 
**ObservedOn** | **DateOnly** | When the site was read for it | [optional] 
**OriginalStatement** | **string** | The site&#39;s wording, when the team reworded the fact | [optional] 
**ConflictKey** | **string** | Groups a conflict&#39;s options (the team&#39;s fact and what the site says against it) | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

