## Konfigurace crawleru

- `createWebsiteRecord(required url, boundaryRegex, periodicityInSeconds, required label, required isActive, required tags) returns IActionResponse`
- `updateWebisteRecord(required recordId, url, boundaryRegex, periodicityInSeconds, lable, isActive, tags) returns IActionResponse`
- `deleteWebsiteRecord(required recordId: number) returns IActionResponse`

## Čtení dat

### Website records

- `getWebsiteRecords(sortBy, required limit, required offset, filterByURL, filterByLabel,  [filterByTags]) returns [IWebsiteRecord]`
    - sortBy může nabývat těchto hodnot: "url", "lastExecution"
    - velikost vráceného pole má limit 100 prvků
- `getWebsiteRecordDetails(required websiteRecordId) returns {IWebsiteRecord}`

### Executions - GraphQL

- TBA

## Operace

- `startCrawl(required recordId) returns bool success`

