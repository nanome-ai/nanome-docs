---
title: Technical Documentation
---

# Technical Documentation

<IconGrid label="Technical topics">
<IconCard icon="topology-star-3" title="Architecture and deployment" href="#architecture">How an enterprise deployment is laid out.</IconCard>
<IconCard icon="tool" title="Tool creation" href="#tool-creation">Making your own tools for MARA.</IconCard>
<IconCard icon="key" title="API keys" href="#api-keys">Using MARA and Nanome from other applications.</IconCard>
<IconCard icon="lock" title="Authentication" href="#authentication">Single sign-on with SAML, and secrets shared across an organization.</IconCard>
</IconGrid>

## <AppIcon name="topology-star-3" /> Architecture and deployment {#architecture}

MARA can run inside an organization's firewall and connect to its internal informatics systems. The layout of an enterprise deployment:

<vimg src="mara/architecture.png" alt="Inside the customer firewall: the MARA server, the tool server, an internally hosted LLM API, users, and internal services and databases. Outside it: Nanome's authentication and SSO provider, and third-party services and public databases." />

## <AppIcon name="tool" /> Tool creation {#tool-creation}

Custom tools: Python scripts, SQL queries or HTTP endpoints, made on the [Tools page](/mara/tools#creating-a-tool) or imported from GitHub. MARA reads each tool's name and description to decide when to use it. For more, see the [introduction to MARA tool creation](https://nanome.ai/blog/introduction-to-mara-tool-creation/) on Nanome's blog.

## <AppIcon name="key" /> API keys {#api-keys}

Use API keys to let other applications work with MARA and Nanome: tool routes, the `mara-client` Python package, or a chat platform such as Slack or Microsoft Teams. Make keys under **API Keys** on the **System** tab of [Settings](/nanome_web/account#system), each with an expiry date.

<Callout type="warning" title="Keep API keys private">

A key works for anyone who has it, so revoke a key that's no longer used, or that may have leaked.

</Callout>

On the same tab, use [MCP setup](/nanome_web/account#mcp-setup) to connect an AI assistant such as Claude Code to your Nanome projects and workspaces.

## <AppIcon name="lock" /> Authentication {#authentication}

MARA supports single sign-on (SSO) through standard SAML methods, so organizations can manage identity in one place with providers such as Microsoft Entra ID (formerly Azure Active Directory), Okta and other SAML-compliant platforms.

Share secrets, such as an API key, with tools across an organization too. Under **Secrets** on the [Tools page](/mara/tools), set a secret for **my org** or for **myself** with **Create for**.
