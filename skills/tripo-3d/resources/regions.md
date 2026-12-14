# Region and authentication

| Region | Connection | Only MCP endpoint |
|---|---|---|
| Tripo international | tripo | https://openapi-mcp.tripo3d.ai/mcp |

This plugin supports only Tripo international and needs a Tripo international account from https://developers.tripo3d.ai/en. Tripo China accounts, credits, tasks, uploads and downloads are not available through it; never switch to another Tripo endpoint or reuse another account's session.

The official Antigravity MCP docs state that serverUrl is Streamable HTTP with OAuth DCR auto-discovery; the config sends only the two static, non-credential headers (X-Tripo-Client: antigravity and X-Tripo-Distribution: antigravity_plugin) and contains no auth headers, tokens, or client secrets. Public discovery declares register, S256, and refresh_token, and host sign-in, callback, token refresh, and revocation have been verified in Antigravity.

The user completes authorization in the host's authentication UI; authorization codes and tokens must never be sent to the agent or written to the repository. Stop if authorization fails. Disabling or uninstalling the plugin does not revoke access; the user revokes it by deleting the authorized key on the API Keys page of the Tripo console. After the key is deleted, the connection and tool list stay available but balance queries and generation fail, and token refresh keeps the deleted key; the host does not prompt again, so ask the user to sign in again in the host's authentication UI instead of retrying. Tasks stay bound to the account that created them.

Official reference: https://antigravity.google/docs/mcp/ . For install and uninstall steps, see the package root README; this skill never changes any host files automatically.
