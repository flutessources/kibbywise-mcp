# KibbyWise MCP Server — European Pet Comparator & FEDIAF Ration Engine

Official remote **Model Context Protocol (MCP)** connector (`streamable-http`) and **OpenAPI 3.1** specification for [**KibbyWise**](https://kibbywise.com) — the independent European pet nutrition, habitat, walking gear, and husbandry comparator (`2,589` verified references across **5 species families** — dog, cat, small mammals, birds, reptiles — and **30 European retailers**).

- **Website**: [https://kibbywise.com](https://kibbywise.com)
- **Remote MCP Endpoint (`Streamable HTTP`)**: `https://kibbywise.com/api/mcp`
- **OpenAPI 3.1 Specification**: `https://kibbywise.com/openapi.json`
- **AI & Developer Hub**: [https://kibbywise.com/ai](https://kibbywise.com/ai)
- **Dynamic `llms.txt`**: [https://kibbywise.com/llms.txt](https://kibbywise.com/llms.txt)
- **Authentication**: Public read-only (`No Auth` required)
- **Languages**: `fr`, `en`, `de`, `es`, `it`

---

## Exposed MCP Tools (Read-Only, Deterministic)

1. **`search_pet_products`** — Search and rank across 2,589 pet nutrition, harness, habitat, bedding, UVB lighting, hygiene, and enrichment products by species family (`dog`, `cat`, `small_mammal`, `bird`, `reptile`), category, maximum EUR price, and free-text query.
2. **`inspect_pet_product`** — Complete technical sheet with analytical constituents (protein, fat, fiber, ash, estimated carbs), dimensions, species safety notes, and first-party `/offre/` merchant links.
3. **`compare_pet_products`** — Side-by-side comparison matrix for 2 to 4 pet products with objective scores, price per kg / unit, and verified offers.
4. **`calculate_pet_ration`** — FEDIAF Maintenance Energy Requirement (MER) calculator returning daily kcal need, grams/day, bag duration in days, and monthly EUR feeding budget for dogs and cats.
5. **`build_pet_starter_kit`** — Assemble a safety-checked species starter kit with EUR budget breakdown and clean first-party offer links.

---

## Quick Connect

### Claude (`claude.ai` / Claude Desktop)
Add as a Remote MCP Connector:
```text
https://kibbywise.com/api/mcp
```

### Cursor / Windsurf / Generic MCP Client (`mcp.json`)
```json
{
  "mcpServers": {
    "kibbywise": {
      "type": "streamable-http",
      "url": "https://kibbywise.com/api/mcp"
    }
  }
}
```

### ChatGPT Actions / OpenAPI 3.1 Clients
Import schema directly from:
```text
https://kibbywise.com/openapi.json
```

### Google Gemini CLI Extension
```bash
gemini extensions install https://github.com/flutessources/kibbywise-mcp
```

---

## Editorial Independence & Privacy
- **Zero sponsored rankings**: scores and safety warnings are computed deterministically from analytical labels, dimensions, and species husbandry standards ([Transparency Charter](https://kibbywise.com/transparence)).
- **Zero cookies / Zero PII**: stateless read-only queries ([Privacy Policy](https://kibbywise.com/confidentialite)).
