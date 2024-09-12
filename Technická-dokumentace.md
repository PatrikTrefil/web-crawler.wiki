## Neo4j model

### Labels

- `Record` - node describes a WebsiteRecord
- `WebPage` - node describes a web page
- `Execution` - directed relationship between `Record` and `WebPage` describing the execution (ID)
- `Link`
  - directed relationship
  - this relationship _may_ hold information about the crawled data
  - between two nodes with the label `WebPage` describes the access of the target web page from the source web page
  - between `Record` and `WebPage` describes the start of the crawl based on Record in WebPage

## Použité technologie

- JavaScript/TypeScript pro backend i frontend
- npm jako package manager
- Prettier pro formátování
- ESLint pro lintování TypeScript
- Apache web server
- Docker pro kontejnery
- npm workspaces and TurboRepo na management monorepozitáře

# Frontend

- React
- [`create-react-app`](https://create-react-app.dev/)
- [Kreslení grafů AlchemyJS](https://graphalchemist.github.io/Alchemy/#/)
- Bootstrap

# Backend

- ExpressJS
- [Parcel](https://parceljs.org/)
- [Apify SDK](https://sdk.apify.com/)?
- [puppeteer](https://www.npmjs.com/package/puppeteer)?
- [playwright](https://www.npmjs.com/package/playwright)?
- [neo4j](https://neo4j.com/) ?
