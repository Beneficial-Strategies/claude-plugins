# ISO 20022 MCP (plugin)

Query the complete ISO 20022 financial messaging specification from your AI coding agent: the messages, their components and fields, code sets, business concepts, and what changed between versions. The plugin connects your agent to the hosted ISO 20022 MCP server and adds skills that teach the agent how to use it.

The server is a separate service of Beneficial Strategies, free to start (a time-limited trial, then a free plan) with paid plans for more. This plugin is open source under the [MIT License](../../LICENSE); the service has its own terms.

## Get it

Add it from Anthropic's directory. The steps for adding it by hand are in the [main README of this repository](../../README.md).

## Sign in

The first time the agent uses the server, your client opens a sign-in (Google or GitHub). No credit card is needed to start. You accept the service's agreement once, and some plans ask you to confirm a billing email address; the agent will tell you when a step is pending. If you cannot use OAuth, the server also accepts an API key (see the [connect page](https://iso20022-mcp.beneficialstrategies.com/connect)).

## First things to try

Type `/iso20022-mcp:start`, or just ask:

- "What can I do with the ISO 20022 server, and which plan am I on?"
- "Show me the fields of pain.001.001.12."
- "What code values does `ChargeBearerType1Code` define?"
- "What changed between pacs.008.001.08 and pacs.008.001.11?"
- "Which messages does FedNow use, and which should I implement first?"
- "Everything I have to implement to handle camt.053."

## Skills

| Skill | When it applies |
|---|---|
| `start` | what to do first, which plan applies, a license or billing step that holds a read, what to ask |
| `repository-guide` | how the specification is organized: layers, identifiers, choices, code sets |
| `popular-messages` | which messages are widely used, by scheme |

Skills are plain text of ours and contain none of ISO's material.

## What the server's tools can do

The server's tools are listed by the client. Most of what the agent does is read: `read_resource` only reads the specification and your account and plan information. The other tools write something, and this is what each one does:

| Tool | What it does |
|---|---|
| `subscribe` | Makes a link to a checkout page hosted by Stripe for the Pro plan. It charges nothing; you choose on that page whether to pay. |
| `subscribe_organization` | The same for an organization: a checkout link for a number of seats, with the organization's name and the address for invoices. It charges nothing itself. |
| `manage_billing` | Makes a link to the Stripe-hosted portal, where you can cancel the subscription, change the payment method, download invoices or change the plan. It changes nothing itself. |
| `review_and_agree_to_terms` | Shows an agreement in full. It records your acceptance only when you confirm after reading it. |
| `confirm_billing_email` | Shows the billing privacy notice and, once you choose an address, sends that address one message with a link; the address becomes your billing contact when the link is opened. |
| `link_prior_contact` | Joins an earlier record made under another email address (a contact form or a conversation with us) to your account, so that we have one record of you. It refuses when that address belongs to another paying account. |
| `generate_seat_tokens` | For an organization's administrator: makes seat tokens, valid for 7 days, to give to people who should join the organization. |
| `redeem_seat_token` | Uses a seat token you were given to join an organization at the Enterprise tier. The token is used up. |
| `remove_organization_member` | For an organization's administrator: takes a member's Enterprise access away and returns them to the Free plan. Their account and sign-in stay. |

No tool takes payment by itself, deletes an account or changes anything outside your own account and your own organization. The agent is told to use these tools only when you ask, and to describe what they do first. To close your account and delete your data, write to the address under Privacy.

## Privacy

The plugin itself collects nothing and runs no code on your machine: it points your client at the hosted server. The server needs you to sign in with Google or GitHub, and receives your email address, profile name and the provider's account identifier. It logs which tools you call and which resources you read (by address, with the parameters you send, such as the text of a search), with the time and your plan, and keeps your account, subscription and agreements; it does not log the content of your conversations with your AI assistant, does not sell your data and does not use it to train AI models. Because search text is logged, ask about the specification and not about your customers: put no account numbers or other sensitive personal data in a request. Payments are handled by Stripe, so we never see your card details; email is sent through Resend; the contact form and billing contact are kept in HubSpot.

Retention and deletion: service logs are deleted automatically after 30 days. Account data is stored in the United States, in a Google Cloud database, and kept for as long as your account is active plus a reasonable period afterward for legal and operational purposes. You can ask us at any time to delete your account data, which closes your account. The full policy is the [privacy policy](https://beneficialstrategies.com/privacy/). Questions and deletion requests: [support@beneficialstrategies.com](mailto:support@beneficialstrategies.com).

## Help

[support@beneficialstrategies.com](mailto:support@beneficialstrategies.com), or the [product page](https://beneficialstrategies.com/product/mcp-server/). Privacy: see the [privacy policy](https://beneficialstrategies.com/privacy/).

## Versions

The plugin follows [semantic versioning](https://semver.org/): a new skill or a new capability raises the minor number, a correction the patch number, and a change that removes or renames something people use the major number. The version is raised in the pull request that changes what the plugin gives its users, and not for a change to this repository's workflows or documents.
