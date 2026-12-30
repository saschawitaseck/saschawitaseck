### Hi, I'm Sascha Witaseck. I'm building [Carver](https://meetcarver.com).

Carver is the all-in-one platform local businesses run on. I'm building it to be the place every local business runs on in the future. Carver answers customer inquiries with AI drafts the owner approves, tracks bookings, dates and payments, and writes follow-ups. I'm also building a way for local owners to connect and work together, so a few of them can take on a big job as if they were one company. Carver launches in early 2027.

I work in the open on the protocols agents use to discover, hold and book a service.

#### Merged upstream

Seven of my pull requests have been merged by the maintainers of these projects:

- [a2aproject/a2a-python #1644](https://github.com/a2aproject/a2a-python/pull/1644): warn when `TaskUpdater.add_artifact` is called after a terminal status
- [google/adk-js #1629](https://github.com/google/adk-js/pull/1629): ask for confirmation before running a consequential WebMCP tool
- [Universal-Commerce-Protocol/ucp-schema #129](https://github.com/Universal-Commerce-Protocol/ucp-schema/pull/129): prune conditionals that require an omitted property
- [Universal-Commerce-Protocol/conformance #181](https://github.com/Universal-Commerce-Protocol/conformance/pull/181): check that a 409 idempotency conflict leaves the checkout unchanged
- [Universal-Commerce-Protocol/conformance #182](https://github.com/Universal-Commerce-Protocol/conformance/pull/182): check that order webhook signatures cover `webhook-id` and `webhook-timestamp`
- [Universal-Commerce-Protocol/conformance #188](https://github.com/Universal-Commerce-Protocol/conformance/pull/188): give the core tests the default conformance input
- [Universal-Commerce-Protocol/conformance #194](https://github.com/Universal-Commerce-Protocol/conformance/pull/194): fail the test when the server returns a refusal instead of a checkout

Approved, not yet merged: [Universal-Commerce-Protocol/conformance #207](https://github.com/Universal-Commerce-Protocol/conformance/pull/207) and [#223](https://github.com/Universal-Commerce-Protocol/conformance/pull/223), each approved once by carolinerg1.

#### Open-source protocol packages

- [booked-services-kit](https://github.com/saschawitaseck/booked-services-kit): runnable checks for the booked-service lifecycle (hold, deposit, withdrawal, reschedule, no-show) across UCP, ACP, AP2, A2A and MCP. Install it from [PyPI](https://pypi.org/project/booked-services-kit/) with `pip install booked-services-kit`.
- [venue-booking-mcp](https://github.com/saschawitaseck/venue-booking-mcp): a small reference MCP server for booking event venues. Fake data, a [hosted demo](https://venue-booking-mcp.sascha-ab7.workers.dev/), and every write stops at pending owner approval. Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.saschawitaseck%2Fvenue-booking-mcp/versions/0.5.0).
- [webmcp-local](https://github.com/saschawitaseck/webmcp-local): zero-dependency TypeScript toolkit and CLI. It checks a local business page's JSON-LD, registers [W3C WebMCP](https://github.com/webmachinelearning/webmcp) tools, and writes `/llms.txt`.
- [ucp-commitment-terms](https://github.com/saschawitaseck/ucp-commitment-terms): executable checks and fixtures for commitment terms in UCP local services, such as withdrawal deadlines and no-show evidence. A personal project, not an official UCP repository.
- [ucp-conformance-action](https://github.com/saschawitaseck/ucp-conformance-action): an unofficial GitHub Action that runs the UCP project's own conformance suite against any UCP server URL and fails the job when the server breaks a tested rule.

#### Carver integrations

- [carver-inquiry-form](https://github.com/saschawitaseck/carver-inquiry-form): inquiry forms for WordPress and Wix and an inquiry reader for Gmail, for any local business. The WordPress plugin is submitted to the WordPress.org Plugin Directory and is waiting for review.
- [carver-integrations](https://github.com/saschawitaseck/carver-integrations): Carver integrations for Microsoft 365 Copilot, QuickBooks Online, Square and HighLevel.
- [meetcarver-js](https://github.com/saschawitaseck/meetcarver-js): a read-only JavaScript SDK and CLI for Carver's public guides and job fee estimates.

#### Standards

- W3C WebMCP: [issue #443](https://github.com/webmachinelearning/webmcp/issues/443) on pending tool executions across unload, back/forward cache, and prerendering, plus review notes on [#423](https://github.com/webmachinelearning/webmcp/pull/423#issuecomment-7995560245) and [#440](https://github.com/webmachinelearning/webmcp/pull/440#issuecomment-8125485111).
- [W3C Agentic Web charter discussion #999](https://github.com/w3c/charter-drafts/issues/999#issuecomment-7986729979): an implementation note on whether consequential tools actually ask for confirmation.
- [AAIF Agentic Commerce Working Group #14](https://github.com/aaif/wg-agentic-commerce/pull/14): participant input on booked services for the capability map (hold, deposit, withdrawal, reschedule, no-show).
- [IETF DAWN use-cases draft #78](https://github.com/danielkinguk/discovery/pull/78): a scenario for delegated booking-agent discovery for a local-service business.
- [UCP Local Services #922](https://github.com/Universal-Commerce-Protocol/ucp/issues/922#issuecomment-7520826121): venues, holds that last weeks, and deposit schedules.

[Reproduce my research on venue software](https://github.com/saschawitaseck/wedding-venue-software-research) · [See the public page checks](https://github.com/saschawitaseck/carver-public-web-checks)

[meetcarver.com](https://meetcarver.com) · [LinkedIn](https://www.linkedin.com/in/saschawitaseck/) · [X](https://x.com/saschawitaseck)
