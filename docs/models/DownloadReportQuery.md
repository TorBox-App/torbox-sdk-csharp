# TorBox.Sdk.Model.DownloadReportQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **long** | The ID of the download to report. Required. | 
**Reason** | **DownloadReportReason** | Why the download is reported, one of &#x60;not_working&#x60;, &#x60;malware&#x60;, &#x60;copyright&#x60;, &#x60;slow_download&#x60;, &#x60;illicit_content&#x60; or &#x60;missing_files&#x60;. Required. | 
**Type** | **DownloadReportType** | The download&#39;s type, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Required. | 
**Comment** | **string** | More detail about the problem, at most 500 characters. Accented letters are reduced to their base letter and other characters outside plain ASCII are removed. Optional. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

