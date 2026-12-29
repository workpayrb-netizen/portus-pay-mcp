# Install Portus Pay Fee & Margin Audit MCP Server (Cline)

**Portus Pay Fee & Margin Audit** is a hosted, stateless, read-only remote Model Context Protocol (MCP) server at `https://pay.portus.co.za/mcp` that compares card processing, international, FX, and dispute fees across digital payment platforms (such as Stripe, PayPal, Whop, and Merchants of Record).

## Security & Trust Notice

* **Read-only estimation tool only.**
* **No wallet custody** and **no crypto wallets**.
* **No payment processing, transfers, or financial transactions.**
* **No user account, no API keys, no OAuth login, and no credentials required.**

## Requirements

* No local installation needed (no Node.js, Python, Docker, or environment variables).
* Internet access to reach `https://pay.portus.co.za/mcp`.
* Cline (IDE extension or CLI).

## Recommended Setup (JSON Config)

Add the following entry to Cline's MCP settings file (`cline_mcp_settings.json`).

> **Important:** `"type"` **must** be set to `"streamableHttp"` (camelCase, no hyphen). Omitting `"type"` or writing `"streamable-http"` causes Cline to fall back to the legacy SSE transport and fail with an HTTP `405` error.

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
```

### Where to paste it

* **Cline IDE extension (VS Code / Cursor / Windsurf):**
  1. Click the **Cline** icon in the sidebar.
  2. Click the **MCP Servers** icon (stacked server icon) in the top toolbar of the Cline panel.
  3. Open the **Configure** tab and click **Configure MCP Servers**.
  4. Merge the `"portus-pay"` block into `"mcpServers"` and save the file.
* **Cline IDE extension (No-JSON Alternative):**
  1. In **MCP Servers**, open the **Remote Servers** tab.
  2. **Server Name:** `portus-pay`
  3. **Server URL:** `https://pay.portus.co.za/mcp`
  4. **Transport Type:** Select **Streamable HTTP** (not SSE Legacy).
  5. Click **Add Server**.
* **Cline CLI:**
  * Config file path: `~/.cline/data/settings/cline_mcp_settings.json`
  * Or run this single command:
    ```bash
    cline mcp add portus-pay [https://pay.portus.co.za/mcp](https://pay.portus.co.za/mcp) --transport http --yes
    ```

## Protocol Details (Stateless MCP `2026-07-28`)

* **Endpoint:** `https://pay.portus.co.za/mcp`
* **Transport:** Streamable HTTP (`streamableHttp`), stateless — no `initialize` handshake and no `Mcp-Session-Id` session header required.
* **Discovery RPC:** `server/discover` with header `MCP-Protocol-Version: 2026-07-28` and `Mcp-Method: server/discover`.

## Verify the Installation

1. Reload or refresh MCP Servers in Cline and confirm `portus-pay` shows as enabled/connected with its available tools listed.
2. *(Optional HTTP health check)* Send a `POST` request to `https://pay.portus.co.za/mcp` with headers:
   * `Content-Type: application/json`
   * `Accept: application/json, text/event-stream`
   * `MCP-Protocol-Version: 2026-07-28`
   * `Mcp-Method: server/discover`

   And JSON body:
   ```json
   {
     "jsonrpc": "2.0",
     "id": 1,
     "method": "server/discover",
     "params": {
       "_meta": {
         "io.modelcontextprotocol/protocolVersion": "2026-07-28",
         "io.modelcontextprotocol/clientCapabilities": {},
         "io.modelcontextprotocol/clientInfo": {
           "name": "cline-install-check",
           "version": "1.0.0"
         }
       }
     }
   }
   ```
   A healthy response returns HTTP `200` with `"supportedVersions"` containing `"2026-07-28"`.
3. Ask Cline to run a read-only test prompt using any discovered tool from `portus-pay` (for example: *"Use portus-pay to compare net merchant take-home across payment processors for $25,000/month GMV"*).

## Troubleshooting

* **HTTP `405` / SSE fallback error:** Check `cline_mcp_settings.json` and confirm `"type": "streamableHttp"` is spelled with camelCase and no hyphen.
* **Cannot reach endpoint / connection error:** Verify `https://pay.portus.co.za/mcp` is live and reachable from your network. Note: on Windows PowerShell 5.1, use `curl.exe` instead of `curl` if testing manually.

## Repository & Support

* **GitHub Repository:** https://github.com/workpayrb-netizen/portus-pay-mcp
* **Remote MCP Endpoint:** https://pay.portus.co.za/mcp
* **Service Overview:** https://pay.portus.co.za
