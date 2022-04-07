`IWebsiteRecordTemplate` je *website record*, kde pouze data důležitá pro
konfiguraci crawleru. `websiteRecord` je potomek typu `websiteRecordTemplate`
a navíc obsahuje metadata jako ID, lastModificationDateTime, ...

## Konfigurace crawleru

- `createWebsiteRecord({IWebsiteRecordTemplate}) returns recordId`
- `updateWebisteRecord({IWebsiteRecordUpdate})`
- `deleteWebsiteRecord(required recordId)`

## Čtení dat

- `getWebsiteRecordIds() returns [websiteRecordIds]`
- `getWebsiteRecordDetails(required websiteRecordId) returns {IWebsiteRecord}`
- `getCrawlExecutions(required crawlId) returns [executions]`
- `getCrawlExecutionDetails(required crawlId) returns {crawlExecution}`
- `getCrawlNodeDetails(required nodeId) returns {crawlNode}`

## Operace

- `startCrawl() returns bool success`

## GraphQL

- TBA