## Konfigurace crawleru

- `createWebsiteRecord(required url, boundaryRegex, periodicityInSeconds, required label, required isActive, required tags)`
- `updateWebisteRecord(required recordId, url, boundaryRegex, periodicityInSeconds, lable, isActive, tags)`
- `deleteWebsiteRecord(required recordId: number)`

## Čtení dat

### Website records

- `getWebsiteRecords(sortBy, required limit, required offset, filterByURL, filterByLabel,  [filterByTags]) returns { int totalCount, [IWebsiteRecord] }`
    - sortBy může nabývat těchto hodnot: "url", "lastExecution"
    - velikost vráceného pole má limit 100 prvků
- `getWebsiteRecordDetails(required websiteRecordId) returns {IWebsiteRecord}`

### Executions - GraphQL

- TBA

## Operace

- `startCrawl(required recordId) returns bool success`

