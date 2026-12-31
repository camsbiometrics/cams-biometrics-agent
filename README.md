# Cams Biometric Agent for Gemini CLI

Connect Gemini CLI to your Cams Biometrics account. Ask Gemini about your
devices, device users and attendance, and (with write access) make changes,
in plain language.

This extension only registers the existing Cams MCP connector with Gemini CLI.
It contains no server code.

## What it can do

- **Read your data:** devices and their health, attendance, device users, connectors,
  support tickets, invoices and renewals.
- **Troubleshoot:** ask why punches are not arriving from a device.
- **Make changes** (needs write access): add or copy users, enrol users, open a
  door, restart a device, raise a support ticket. Opening a door may also need the
  account owner's approval in Cams.

Orders and renewals create an unpaid proforma invoice; you pay on the Cams website.

## Prerequisites

- [Gemini CLI](https://geminicli.com) installed.
- A Cams Biometrics account (portal at https://camsbiometrics.com) with MCP
  access. It is switched on the first time you connect; if your organisation
  has been switched off by Cams you will see a "contact Cams" message.
- A browser on the same machine as Gemini CLI, for sign-in.

## Install

```
gemini extensions install https://github.com/camsbiometrics/cams-biometrics-agent
```

## Sign in

The connector is `https://agents.camsbiometrics.com` (use it exactly as shown,
without `/mcp`). After installing, start Gemini CLI and run:

```
/mcp auth cams-biometrics-agent
```

Your browser opens the Cams sign-in page. Sign in and approve the access
request. Each connection is listed under **Connected Apps** in the Cams portal,
where you can revoke it at any time.

### Using an API key instead

For setups that cannot open a browser, create a key in the portal under
**AI Assistants > API Keys** (read only, or read and make changes). Register
the connector by hand instead of using sign-in:

```
gemini mcp add --transport http --scope user cams-biometrics-agent https://agents.camsbiometrics.com --header "Authorization: Bearer <your-api-key>"
```

Never commit or share your key. Revoke it in the portal if it leaks.

An API key covers devices, device users and attendance. Terminal
diagnosis, support tickets, connector
changes, orders, renewals and the wallet need the browser sign-in. A key also opens
doors without the owner's approval step, so share it with care.

## Updating from 1.0.1

The server address changed. After `gemini extensions update cams-biometrics-agent`,
run `/mcp auth cams-biometrics-agent` once to sign in again if Gemini CLI asks.

## Troubleshooting

- **"MCP access is not enabled for this account":** contact Cams to finish
  setup. Reconnecting will not help.
- **Sign-in page does not open:** run `/mcp auth cams-biometrics-agent` on a machine with a
  browser, or use an API key.
- **Tools missing after sign-in:** run `/mcp` to check that `cams-biometrics-agent` shows as
  connected, then restart Gemini CLI.

## Support

- E-mail: support@camsbiometrics.com
- Documentation: https://agents.camsbiometrics.com/docs
- WhatsApp support: +91-98409-81006
- Sales: +91-98409-41006
