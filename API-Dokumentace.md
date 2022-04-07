## Konfigurace crawleru

- `createCrawl(URL, boundaryRegex, periodicity, label, active, tags) returns id`
- `updateCrawl(required crawlId, URL, boundaryRegex, periodicity, label, active, tags)`
- `deleteCrawl(required crawlId)`

## Čtení dat

- `getCrawlIds() returns [crawlIds]`
- `getCrawlDetails(required crawlId) returns (URL, boundaryREgex, periodicity, label, active, tags)`
- `getCrawlExecutions(required crawlId) returns [executions]`
- `getCrawlExecutionDetails(required crawlId) returns {crawlExecution}`
- `getCrawlNodeDetails(required nodeId) returns {crawlNode}`