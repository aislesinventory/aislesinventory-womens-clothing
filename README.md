# aisles-womens-clothing

The official CLI and JavaScript client for [Aisles Women's Clothing](https://aislesinventory-womens-clothing.com/): women's clothing in stock and prices across stores. Read-only, no key.

```sh
npx -y aisles-womens-clothing search "dress" --city chicago
npx -y aisles-womens-clothing ask "where can I buy dress in miami"
```

```js
const { createClient } = require('aisles-womens-clothing');
const aisles = createClient(); // https://aislesinventory-womens-clothing.com
const r = await aisles.search({ q: 'dress', city: 'chicago' });
```

API docs: https://aislesinventory-womens-clothing.com/developers · OpenAPI: https://aislesinventory-womens-clothing.com/openapi.json · MCP: https://aislesinventory-womens-clothing.com/mcp
