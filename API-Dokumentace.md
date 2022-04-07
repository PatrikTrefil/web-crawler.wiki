## Konfigurace crawleru

- `createWebsiteRecord(URL, boundaryRegex, periodicity, label, active, tags) returns id`
- `updateWebisteRecord(required recordId, URL, boundaryRegex, periodicity, label, active, tags)`
- `deleteWebsiteRecord(required recordId)`

## Čtení dat

- `getWebsiteRecordIds() returns [websiteRecordIds]`
- `getWebsiteRecordDetails(required websiteRecordId) returns (URL, boundaryREgex, periodicity, label, active, tags)`
- `getCrawlExecutions(required crawlId) returns [executions]`
- `getCrawlExecutionDetails(required crawlId) returns {crawlExecution}`
- `getCrawlNodeDetails(required nodeId) returns {crawlNode}`