# Install Portus Pay Fee & Margin Audit (Remote MCP)

This is a **read-only, stateless remote MCP server** (`https://pay.portus.co.za/mcp`) that estimates payment processing, international card, FX conversion, and chargeback dispute fees across Stripe US, Whop, PayPal US, and Paddle.

- **No local install or cloning required**
- **No API keys, OAuth login, or credentials required**
- **No wallet custody, financial transactions, or external data access**

## Cline Configuration

Add this entry to `cline_mcp_settings.json` (under `mcpServers`):

```json
{
  "mcpServers": {
    "portus-pay": {
      "type": "streamableHttp",
      "url": "[https://pay.portus.co.za/mcp](https://pay.portus.co.za/mcp)",
      "disabled": false,
      "autoApprove": []
    }
  }
}
