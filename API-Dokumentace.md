`IWebsiteRecordTemplate` je *website record*, kde pouze data důležitá pro
konfiguraci crawleru. `websiteRecord` je potomek typu `websiteRecordTemplate`
a navíc obsahuje metadata jako ID, lastModificationDateTime, ...

## Konfigurace crawleru

- `createWebsiteRecord({IWebsiteRecordTemplate}) returns recordId`
- `updateWebisteRecord({IWebsiteRecordUpdate})`
- `deleteWebsiteRecord(required recordId)`

## Čtení dat

### Website records

- `getWebsiteRecords(required IWebsiteRecordQuery) returns [IWebsiteRecord]`
- `getWebsiteRecordDetails(required websiteRecordId) returns {IWebsiteRecord}`

### Executions - GraphQL

- TBA

## Operace

- `startCrawl() returns bool success`

