# TorBox.Sdk.Api.DownloadsApi

All URIs are relative to *https://api.torbox.app*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetDownloadList**](DownloadsApi.md#getdownloadlist) | **GET** /v1/api/downloads/mylist | Get Download List |
| [**ReportDownload**](DownloadsApi.md#reportdownload) | **POST** /v1/api/downloads/report | Report Download |
| [**SearchDownloads**](DownloadsApi.md#searchdownloads) | **GET** /v1/api/downloads/search | Search Downloads |

<a id="getdownloadlist"></a>
# **GetDownloadList**
> GetDownloadListResponse GetDownloadList (bool bypassCache = null, long offset = null, long limit = null, bool files = null, bool active = null, bool cached = null, bool airlocked = null, bool hasTags = null, List<string> tag = null, string tagMatch = null, List<string> downloadState = null, List<string> progress = null, List<string> downloadSpeed = null, List<string> eta = null, List<string> size = null, List<string> type = null, List<long> torrentId = null, List<long> usenetId = null, List<long> webdlId = null)

Get Download List

### Overview  Gets the user's torrents, usenet downloads and web downloads in one list, newest first. Each item has the same fields as in the list of its own type (Get Torrent List, Get Usenet List, Get Web Download List), plus `download_type`, which is `torrent`, `usenet` or `webdl`, and minus a few that are left out: `auth_id` and `server` on every item, `long_term_seeding` and `download_path` on torrents, and `download_id` on usenet and web downloads. Unlike those lists, `files` defaults to false here, so items leave out `files` and `expires_at` unless you send `files=true`. Web downloads are spelled `webdl` here, in `download_type` and in the `type` filter.  ### Order and paging  Items are sorted by `created_at`, newest first. Items created at the same moment are ordered by type (torrents, then usenet downloads, then web downloads), then by `id`, highest first. Torrents with no `created_at` come last. `offset` and `limit` page through the sorted list, and a response holds at most `limit` items. The list is read live, so it always shows the current state of each download.  ### Filtering  Every filter is optional. Several filters combine with AND: an item is returned only when it matches all of them, for example `?type=torrent&type=usenet&cached=true`. `offset` and `limit` then page through the matching items.  - `type` can be repeated, and keeps only those download types.  - `torrent_id`, `usenet_id` and `webdl_id` can each be repeated, and limit the list to the items they name: `?torrent_id=5&torrent_id=9&usenet_id=12` returns at most those three items. Types with no ids given are left out. Ids that don't exist, or that belong to another user, are simply missing from the list. They combine with every other filter, so `?type=usenet&torrent_id=5` returns an empty list.  - `tag` can be repeated (`?tag=favorite&tag=important`). With `tag_match=any`, the default, an item needs at least one of the tags. With `tag_match=all` it needs every one of them. Tags are compared ignoring case.  - `download_state` can be repeated, and matches the whole state exactly, ignoring case. Give the full text, for example `failed (uploading)`: `failed` alone does not match it. The states differ by type; see the list endpoint of each type for its common states.  - The number filters (`progress`, `download_speed`, `eta` and `size`) take `op:number` values, where `op` is `gt` (greater than), `gte` (at least), `lt` (less than), `lte` (at most) or `eq` (equal to). Repeat a filter to combine comparisons: `?eta=gte:60&eta=lt:3600` returns items with an ETA of at least one minute and under one hour. Every comparison must hold. `progress` accepts decimals (`progress=gte:0.5`); the other filters take whole numbers. An item with no value for the field never matches. `eq` compares decimals exactly, so on `progress` it is meant for `eq:0` and `eq:1`.  - Bounds that contradict each other, such as `progress=gt:0.9&progress=lt:0.1`, return an empty list.  - Torrent-only filters (`private`, `seed`, `has_magnet`, `seeds`, `peers`, `upload_speed`, `ratio`) are not available here and are ignored. Use Get Torrent List for them.  - A value of the wrong type, such as `size=gt:abc`, `size=100` (no operator), `size=gt:1.5` (a decimal for a whole-number field), `type=webdownload` or `tag_match=some`, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Authorization  Requires an API key using the Authorization Bearer Header. 


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **bypassCache** | **bool** | Accept cached data only if it is at most 3 seconds old. | [optional] [default to false] |
| **offset** | **long** | Determines how many matching items to skip. Default is 0. Optional. | [optional] [default to 0] |
| **limit** | **long** | Determines the number of items to recieve per request. Default is 1000. Optional. | [optional] [default to 1000] |
| **files** | **bool** | Include each item&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the list leaves them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [optional] [default to false] |
| **active** | **bool** | Shows only active (true) or only inactive (false) downloads. Optional. | [optional]  |
| **cached** | **bool** | Shows only cached (true) or only uncached (false) downloads. Optional. | [optional]  |
| **airlocked** | **bool** | Shows only airlocked (true) or only not airlocked (false) downloads. Optional. | [optional]  |
| **hasTags** | **bool** | Shows only downloads with at least one tag (true), or with no tags (false). Optional. | [optional]  |
| **tag** | [**List&lt;string&gt;**](string.md) | Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. | [optional]  |
| **tagMatch** | **string** | How several tags match. &#x60;any&#x60; (the default) needs one of them, &#x60;all&#x60; needs every one. Optional. | [optional] [default to any] |
| **downloadState** | [**List&lt;string&gt;**](string.md) | Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. | [optional]  |
| **progress** | [**List&lt;string&gt;**](string.md) | Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is &#x60;op:number&#x60;. Repeat it to combine comparisons, for example &#x60;progress&#x3D;gte:0.5&amp;progress&#x3D;lt:1&#x60;. Optional. | [optional]  |
| **downloadSpeed** | [**List&lt;string&gt;**](string.md) | Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | [optional]  |
| **eta** | [**List&lt;string&gt;**](string.md) | Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons, for example &#x60;eta&#x3D;gte:60&amp;eta&#x3D;lt:3600&#x60;. Optional. | [optional]  |
| **size** | [**List&lt;string&gt;**](string.md) | Shows only downloads whose size, in bytes, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | [optional]  |
| **type** | [**List&lt;string&gt;**](string.md) | Shows only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | [optional]  |
| **torrentId** | [**List&lt;long&gt;**](long.md) | Shows only the torrents with these ids. Repeat it for several ids. Optional. | [optional]  |
| **usenetId** | [**List&lt;long&gt;**](long.md) | Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. | [optional]  |
| **webdlId** | [**List&lt;long&gt;**](long.md) | Shows only the web downloads with these ids. Repeat it for several ids. Optional. | [optional]  |

### Return type

[**GetDownloadListResponse**](GetDownloadListResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Validation Error |  -  |
| **429** | Too Many Requests |  -  |
| **500** | Internal Server Error |  -  |
| **503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="reportdownload"></a>
# **ReportDownload**
> ReportDownloadResponse ReportDownload (DownloadReportQuery downloadReportQuery)

Report Download

### Overview  Reports one of the user's downloads to the TorBox Safety team, for example because it contains malware, is missing files or does not work. The download is named by its `id` and `type`, and must belong to the user: an ID that does not exist, or that belongs to another user, returns a 404 `ITEM_NOT_FOUND`.  A user can have one open report per download. While an earlier report of the same download by the same user is still pending, another report returns a 409 `DUPLICATE_ITEM` and nothing is saved, whatever its reason. Once the TorBox Safety team has approved or rejected that report, the download can be reported again.  ### Reasons  `reason` must be one of:  - `not_working`  - `malware`  - `copyright`  - `slow_download`  - `illicit_content`  - `missing_files`  `reason` and `type` ignore case. Any other value, or a `comment` longer than 500 characters, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Authorization  Requires an API key using the Authorization Bearer Header. 


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **downloadReportQuery** | [**DownloadReportQuery**](DownloadReportQuery.md) |  |  |

### Return type

[**ReportDownloadResponse**](ReportDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **409** | Conflict |  -  |
| **422** | Validation Error |  -  |
| **429** | Too Many Requests |  -  |
| **500** | Internal Server Error |  -  |
| **503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="searchdownloads"></a>
# **SearchDownloads**
> SearchDownloadsResponse SearchDownloads (string query, long offset = null, long limit = null, bool files = null, List<string> type = null, bool cached = null, List<string> tag = null)

Search Downloads

### Overview  Searches the user's torrents, usenet downloads and web downloads by name and by file name, and returns the matches newest first. The items have the same fields and the same order as in Get Download List: each has `download_type` (`torrent`, `usenet` or `webdl`), and `files` defaults to false, so items leave out `files` and `expires_at` unless you send `files=true`. Nothing is cached, so results always show the current state of each download.  ### How the query matches  - `query` is split into words on whitespace. Every word must appear, in any order, and case is ignored.  - A word matches any part of the text, as a plain substring. Dots, dashes and underscores are ordinary characters, not word breaks, and `%` and `_` match only themselves.  - An item matches when its name holds every word, or when the file name of one of its files holds every word.  - Only the file's own name is searched, not its folder. Downloads with many files that are stored as a single zip only have that zip's name, `{name}.zip`, to match.  - Hashes, links, paths and tags are not searched. Use `tag` to narrow by tag.  - `query` must have 1 to 200 characters after trimming spaces, and at most 10 different words. Otherwise, or when `query` is missing, the response is a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Filtering and paging  - `type` can be repeated, and keeps only those download types.  - `cached` keeps only cached (true) or uncached (false) items.  - `tag` can be repeated (`?tag=favorite&tag=important`), and keeps items with at least one of the tags, ignoring case.  - Filters combine with the query by AND. `offset` and `limit` then page through the matches, and a response holds at most `limit` items.  - A value of the wrong type, such as `type=webdownload` or `cached=maybe`, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Authorization  Requires an API key using the Authorization Bearer Header. 


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **query** | **string** | The words to find in the download&#39;s name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required. |  |
| **offset** | **long** | Determines how many matching items to skip. Default is 0. Optional. | [optional] [default to 0] |
| **limit** | **long** | Determines the number of items to receive per request. Default is 1000. Optional. | [optional] [default to 1000] |
| **files** | **bool** | Include each item&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the results leave them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [optional] [default to false] |
| **type** | [**List&lt;string&gt;**](string.md) | Searches only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | [optional]  |
| **cached** | **bool** | Shows only cached (true) or only uncached (false) downloads. Optional. | [optional]  |
| **tag** | [**List&lt;string&gt;**](string.md) | Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. | [optional]  |

### Return type

[**SearchDownloadsResponse**](SearchDownloadsResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Validation Error |  -  |
| **429** | Too Many Requests |  -  |
| **500** | Internal Server Error |  -  |
| **503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

