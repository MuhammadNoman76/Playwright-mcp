# HTTP Mode Example

This example demonstrates how to use the Playwright MCP Server in HTTP mode.

## Starting the Server

```bash
# Using npx
npx @muhammadnoman76/playwright-mcp-server --port 8931

# Or after global installation
npm install -g @muhammadnoman76/playwright-mcp-server
playwright-mcp-server --port 8931
```

## Client Configuration

### Claude Desktop

```json
{
  "mcpServers": {
    "playwright": {
      "url": "http://localhost:8931/mcp"
    }
  }
}
```

## Testing

```bash
# Health check
curl http://localhost:8931/health
```
