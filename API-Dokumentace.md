`IWebsiteRecordTemplate` je *website record*, kde pouze data důležitá pro
konfiguraci crawleru. `websiteRecord` je potomek typu `websiteRecordTemplate`
a navíc obsahuje metadata jako ID, lastModificationDateTime, ...

## Konfigurace crawleru

- `createWebsiteRecord(required {IWebsiteRecordTemplate}) returns IActionResponse`
- `updateWebisteRecord(required {IWebsiteRecordUpdate}) returns IActionResponse`
- `deleteWebsiteRecord(required recordId: number) returns IActionResponse`

## Čtení dat

### Website records

- `getWebsiteRecords(required IWebsiteRecordQuery) returns [IWebsiteRecord]`
    - velikost vráceného pole má limit 100 prvků
- `getWebsiteRecordDetails(required websiteRecordId) returns {IWebsiteRecord}`

### Executions - GraphQL

- TBA

## Operace

- `startCrawl() returns bool success`

