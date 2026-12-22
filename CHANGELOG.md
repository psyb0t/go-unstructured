# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.6.1, 2026-12-22

- Added `Page` (`*int`), `PageSize` (`*int`) and `Cursor` (`*string`) to `ListJobsParams`, sent as `page`, `page_size` and `cursor`. The generated `NewListJobsRequest` encodes them.
- Added `ListJobsResponse200Headers` with the fields `XNextCursor` (`*string`), `XPage`, `XPageSize`, `XTotalCount` and `XTotalPages` (all `*int`), and `ListJobsResponse.Headers200`. `ParseListJobsResponse` fills it from the `X-Next-Cursor`, `X-Page`, `X-Page-Size`, `X-Total-Count` and `X-Total-Pages` headers of an HTTP 200 response.
- `ParseListJobsResponse` now accepts an HTTP 400 response without a body and returns it without an error.
- Updated the doc comments on `ListJobs` and `ListJobsWithResponse`. Omitting `page_size` returns all matching jobs, a positive `page_size` paginates, and `created_at` sorting pages with `X-Next-Cursor`.
- No existing field or method was removed or changed.

## v0.6.0, 2026-12-16

- Removed `MongoDBConnectorConfig` and `MongoDBConnectorConfigInput`, along with their `AsMongoDBConnectorConfig`, `AsMongoDBConnectorConfigInput`, `From...` and `Merge...` union methods on the source, destination, create and update connector `_Config` types. Callers that set MongoDB configs must switch to another config type.
- Renamed the generic map config types from `...Config21` to `...Config20`: `CreateSourceConnectorConfig21`, `CreateDestinationConnectorConfig21`, `UpdateSourceConnectorConfig21`, `UpdateDestinationConnectorConfig21`, `SourceConnectorInformationConfig21` and `DestinationConnectorInformationConfig21`. Their `As`, `From` and `Merge` methods are renamed the same way, for example `AsCreateSourceConnectorConfig20`.
- Added `PageFailures` (`*PageFailures`) to `FileStatusNotice`, sent as `page_failures`. It lists which pages a failure or caveat covers.
- Updated the doc comments on `PageFailures` and `FailedFile.PageFailures`.

## v0.5.0, 2026-12-13

- Changed `Host` from `string` to `*string` and `Port` from `int` to `*int` in `RedisDestinationConnectorConfig`, and `Host` from `string` to `*string` in `RedisDestinationConnectorConfigInput`. They are now optional and sent as `host` and `port` only when set. Callers must pass pointers.
- Added `SourceIds` and `DestinationIds` (both `*[]string`) to `UpdateWorkflow`, sent as `source_ids` and `destination_ids`. They replace the workflow's bound sources and destinations, and are mutually exclusive with `source_id` and `destination_id`.
- Updated doc comments: the usage `unit` can now be `pages`, `audio_minutes` or `video_minutes`, and `split=strategy` returns 422 for the audio and video units.

## v0.4.5, 2026-12-12

- Added `ClientId`, `ClientSecret`, `Scope` and `TokenUrl` (all `*string`) to `TeradataSourceConnectorConfig`, `TeradataSourceConnectorConfigInput`, `TeradataDestinationConnectorConfig` and `TeradataDestinationConnectorConfigInput`, sent as `client_id`, `client_secret`, `scope` and `token_url`. They set up OAuth client credentials logon, where `TokenUrl` is the https token endpoint of the identity provider.
- The generated JSON marshal and unmarshal code for the four Teradata configs reads and writes the new fields.
- No existing field was removed or changed.

## v0.4.4, 2026-12-11

- Updated the development image in `Dockerfile.dev` from Go 1.26.11 to Go 1.26.12, pinned by digest. Go 1.26.12 fixes three `net/http` vulnerabilities that `make sec` reported.
- The generated clients and the public API are unchanged.

## v0.4.3, 2026-12-08

- Added `ErrorReason` (`*string`) to `FailedFile`, sent as `error_reason`. It is a machine-readable class for why a file failed, such as `encrypted_pdf`. The value set is open, so treat unknown values as a generic failure.
- Added `Retryable` (`*bool`) to `FailedFile`, sent as `retryable`. `false` means the file itself must change before a rerun can succeed. It is nil when unknown.
- Added `JobDag` (`*map[string]json.RawMessage`) to `JobDetails`, sent as `job_dag`. It holds the workflow graph the job ran, with `nodes`, `edges` and `workflow_settings`, and redacts secret values.

## v0.4.2, 2026-12-03

- Added `Extensions` (`*[]string`) to `SharePointSourceConnectorConfig` and `SharePointSourceConnectorConfigInput`, sent as `extensions`. It limits indexing to files with the listed extensions. Matching is case-insensitive and a leading dot is optional. Leaving it empty indexes every file.
- The generated JSON marshal and unmarshal code for both SharePoint configs reads and writes `extensions`.
- Added example values to the doc comments of `PartitionParameters` fields in the `partition` package, such as `CombineUnderNChars`, `ContentType` and `Encoding`.

## v0.4.1, 2026-12-02

- Added `PageFailures` with the fields `FailedPageCount`, `FailedPageIndices`, `PageIndexBase`, `Reasons` (`*[]PageFailureReason`), `TotalPages` (`*int`), `Truncated` (`*bool`) and `Version`. It carries per-page partition failure detail.
- Added `PageFailureReason` with the fields `Code` and `Count`. It holds a sanitized per-reason count.
- Added `FailedFile.PageFailures` (`*PageFailures`), sent as `page_failures` when set.
- Updated the doc comment on `JobInformation.Reason`. A COMPLETED job in which every discovered file failed can now carry a reason too.

## v0.4.0, 2026-11-25

- Changed `DropboxSourceConnectorConfig.Token` from `string` to `*string`. Callers that assign or read `Token` must pass or dereference a pointer.
- `Token` is now sent with `omitempty`. The generated `MarshalJSON` leaves `token` out when `Token` is nil instead of sending an empty string.

## v0.3.8, 2026-11-20

- Added `Scopes` (`*[]string`) to `DatabricksVDTDestinationConnectorConfig`, `DatabricksVDTDestinationConnectorConfigInput`, `DatabricksVolumesConnectorConfig` and `DatabricksVolumesConnectorConfigInput`. It sets the OAuth scopes the service principal requests, sent as `scopes`. The Databricks SDK requests `all-apis` when it is unset.
- The generated JSON marshal and unmarshal code for the two Databricks connector configs reads and writes `scopes`.

## v0.3.7, 2026-11-13

- Added `JobNoticeNode` with the fields `NodeId`, `NodeName`, `NumDocs` and `NumNotices`. It reports how much work one workflow node left undone.
- Added `JobDetails.WarningNodes` (`*[]JobNoticeNode`) and `JobAggregations.TotalWarnings` (`*int`). A non-zero `TotalWarnings` with no failed documents makes `processing_status` COMPLETED_WITH_ERRORS.
- Added `GetJobFileStatusParams.HasWarnings` (`*bool`), sent as `has_warnings`. True returns only files that carry a notice, false only files that carry none. The generated request builder encodes it.
- Updated the doc comments on the job file-status methods to mention `notices` and `has_warnings`.
- The development image uses Go 1.26.11 (`golang:1.26.11-trixie`), which fixes GO-2026-6859 in `net/http`.

## v0.3.6, 2026-11-05

- Added `FileStatusNotice` with the fields `Message` and `NodeId`, and `FileStatus.Notices` (`*[]FileStatusNotice`). It lists caveats a workflow step reported while still succeeding on a file.
- `ConfluenceSourceConnectorConfig.Spaces` is now sent with `omitempty`. A nil `Spaces` is left out of the JSON instead of being sent as `"spaces": null`.
- Updated the `Url` doc comments on `CreateWebhookChannelRequest` and `UpdateChannelRequest`. They no longer say HTTPS is required.

## v0.3.5, 2026-11-05

- Development image package installation uses HTTPS and bounded retries for signed snapshot indexes and package downloads.
- Regenerated the Platform 3.3.0 client with source index ready/failed notification values, GCS ambient credentials and workflow key updates.

## v0.3.4, 2026-11-03

- Added `PartitionResponse200Headers` with the field `XUnstructuredWarnings` (`*string`), and `PartitionResponse.Headers200`. `ParsePartitionResponse` fills it from the `X-Unstructured-Warnings` header of an HTTP 200 response.
- Updated the `PartitionParameters.HiResModelName` doc comment. The default is `layout_large_1.1.0`, and YOLOX and `layout_v1.x` models are deprecated and run `layout_large_1.1.0` instead.
- The partition spec moved from 1.5.138 to 1.5.141.

## v0.3.3, 2026-11-02

- Added `IncludeAttachments` to `ConfluenceSourceConnectorConfig` and `ConfluenceSourceConnectorConfigInput`. It is an optional `*bool` sent as `include_attachments`.
- Added the notification event type `NotificationEventTypeJobNodeFinished` (`job.node.finished`), and `NotificationEventType.Valid` accepts it.
- Updated the `NotificationEventType` doc comment to say it covers all event types a notification channel can subscribe to.
- The partition spec moved from 1.5.137 to 1.5.138. It adds no change to the generated `partition` client.

## v0.3.2, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.3.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.3.0, 2026-10-22

- Added the account lookup endpoint `GET /api/v1/account` with `Client.GetCredentialAccountApiV1AccountGet`, `ClientWithResponses.GetCredentialAccountApiV1AccountGetWithResponse`, `NewGetCredentialAccountApiV1AccountGetRequest` and `ParseGetCredentialAccountApiV1AccountGetResponse`. It returns the account and workspace of the calling credential.
- Added the types `CredentialAccount` (with `AccountId` and `WorkspaceId`), `GetCredentialAccountApiV1AccountGetParams` (with `UnstructuredApiKey`) and `GetCredentialAccountApiV1AccountGetResponse`.
- Added `GetCredentialAccountApiV1AccountGet` to `ClientInterface` and `GetCredentialAccountApiV1AccountGetWithResponse` to `ClientWithResponsesInterface`. Code that implements either interface, such as a mock, must add the new method. The `Client` and `ClientWithResponses` types already have it.
- The partition spec moved from 1.5.132 to 1.5.137. It adds no change to the generated `partition` client.

## v0.2.0, 2026-10-21

- Removed the OAuth fields `ClientId`, `ClientSecret`, `Scope`, `Token` and `TokenUrl` from `TeradataSourceConnectorConfig`, `TeradataSourceConnectorConfigInput`, `TeradataDestinationConnectorConfig` and `TeradataDestinationConnectorConfigInput`. The upstream spec no longer has them.
- Added `UseSignedInUser` to the four Teradata connector config types, and `SkipEmptyTextElements` to `TeradataDestinationConnectorConfigInput`.
- Added `Key` to `UpdateSourceConnector` and `UpdateDestinationConnector`. The docs for `CreateSourceConnector.Key` and `CreateDestinationConnector.Key` now say the key can be edited later through `PUT`.
- Added the `Split` parameter to `GetAccountConsumedApiV1AccountsAccountIdConsumedGetParams`, with the type `GetAccountConsumedApiV1AccountsAccountIdConsumedGetParamsSplit` and the value `GetAccountConsumedApiV1AccountsAccountIdConsumedGetParamsSplitStrategy`.
- Added the `StrategyQuantity` type, and `Strategies` on `AccountConsumed` and `DayQuantity`. Added `AccountConsumed.StrategiesCountedFrom`.
- Raised the minimum Go version to 1.26.10 in `go.mod`, the dev image and the setup reference, because Go 1.26.9 has the `crypto/x509` flaw GO-2026-6809.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `unstructured`, a REST client generated with oapi-codegen from the Unstructured Platform API OpenAPI 3.1 document, spec version 3.3.0, at https://platform.unstructuredapp.io/openapi.json. It covers sources, destinations, workflows, jobs, templates, notifications and usage.
- Added `partition`, a REST client generated from the Unstructured Partition API OpenAPI 3.1 document, spec version 1.5.132, at https://api.unstructuredapp.io/general/openapi.json. It covers multipart document partitioning.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads both specs, converts unsupported OpenAPI 3.1 schema forms to 3.0 forms and regenerates both clients. The specs are not committed.
- Redundant UUID-or-string unions become `string`, preserving accepted values and producing usable path and query parameters.
- Open-ended additional properties and unspecified JSON response bodies use `json.RawMessage` to preserve JSON values and large integers without untyped deserialization.
- Added the `go-unstructured` agent skill with setup and API usage references.
