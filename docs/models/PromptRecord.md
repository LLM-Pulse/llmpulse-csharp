# LLMPulse.SDK.Model.PromptRecord

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int** |  | 
**PromptText** | **string** |  | 
**CollectionIds** | **List&lt;int&gt;** | Every tag the prompt belongs to | 
**Tags** | [**List&lt;TagRef&gt;**](TagRef.md) |  | 
**Tracked** | **bool** | Whether scheduled runs include this prompt. False when its project is paused or beyond the plan&#39;s project limit, when the prompt is beyond the plan&#39;s prompt limit (the oldest prompts up to the limit run), or while a located prompt is waiting for location tracking rollout | 
**AppUrl** | **string** | Opens this prompt in the app. The link names its project, so it opens there for any user with access to that project | 
**CollectionId** | **int** | Primary tag, when the prompt has one | 
**CountryCode** | **string** |  | 
**LanguageCode** | **string** |  | 
**Location** | [**TrackingLocation**](TrackingLocation.md) |  | [optional] 
**LocationId** | **int** | Saved tracking location ID, or null for country-level prompts | [optional] 
**LocationLabel** | **string** | Saved tracking location label, or null for country-level prompts | [optional] 
**LocationKind** | **string** | Saved tracking location kind (city, neighborhood or point), or null for country-level prompts | [optional] 
**PromptType** | **string** | Search intent: informational, navigational, commercial or transactional. Null until the prompt is classified | 
**BrandKind** | **string** | Brand focus: brand, brand_other or non_brand. Null until the prompt is classified | 
**LastExecutedAt** | **DateTime** | Null until the prompt has run | 
**UntrackedReason** | **string** | Why tracked is false: pitch_project, paused, project_limit, prompt_limit or location_pending. Null when tracked | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

