`websiteRecordTemplate` je *website record*, kde pouze data důležitá pro
konfiguraci crawleru. `websiteRecord` je potomek typu `websiteRecordTemplate`
a navíc obsahuje metadata jako ID, lastModificationDateTime, ...

## Konfigurace crawleru

- `createWebsiteRecord({websiteRecordTemplate}) returns recordId`
- `updateWebisteRecord(required recordId, {websiteRecordTemplate})`
- `deleteWebsiteRecord(required recordId)`

## Čtení dat

- `getWebsiteRecordIds() returns [websiteRecordIds]`
- `getWebsiteRecordDetails(required websiteRecordId) returns (URL, boundaryREgex, periodicity, label, active, tags)`
- `getCrawlExecutions(required crawlId) returns [executions]`
- `getCrawlExecutionDetails(required crawlId) returns {crawlExecution}`
- `getCrawlNodeDetails(required nodeId) returns {crawlNode}`