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
- Nginx web server
- Docker pro kontejnery
- npm workspaces a TurboRepo na management monorepozitáře

# Frontend

- React
- [`create-react-app`](https://create-react-app.dev/)
- [Kreslení grafů Cytoscape.js](https://js.cytoscape.org/)
- Bootstrap

# Backend

- ExpressJS
- [Parcel](https://parceljs.org/)
- [Apify SDK](https://sdk.apify.com/)
- [neo4j](https://neo4j.com/)
