# Portus Pay Fee & Margin Audit MCP Server

A **read-only, stateless remote MCP server** (`https://pay.portus.co.za/mcp`) that compares card processing, international, FX conversion, and dispute fees across Stripe, PayPal, Whop, and Merchant of Record platforms.

- **No API keys required**
- **No wallet custody, no transactions, no user credentials**
- **Protocol:** Stateless remote Streamable HTTP MCP (`2026-07-28`)
- **Full Interactive Calculator:** https://pay.portus.co.za

## What It Does

Ask your AI coding agent or assistant to calculate net merchant take-home across payment providers for any monthly sales volume, average order size, and international transaction share.

## Quick Setup (Remote HTTP MCP)

Add this server to any MCP-compatible client:

```json
{
  "mcpServers": {
    "portus-pay": {
      "type": "http",
      "url": "[https://pay.portus.co.za/mcp](https://pay.portus.co.za/mcp)"
    }
  }
}
