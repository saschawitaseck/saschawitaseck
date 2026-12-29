### Hi, I'm Sascha Witaseck. I'm building [Carver](https://meetcarver.com).

I'm building one app for the office work behind a local business, starting with US wedding venues. A couple asks about a date, comes for a tour and puts down a deposit. I want the owner to be able to see what was promised at each step and decide what Carver can do in their name.

[Watch a 22-second app preview with fictional payments](https://youtu.be/K1GGQoSZIlI) · [Reproduce our venue research](https://github.com/saschawitaseck/wedding-venue-software-research) · [Check public page availability](https://github.com/saschawitaseck/carver-public-web-checks)

I work in the open on the protocols agents use to discover, hold, and book a service.

#### Open-source protocol packages

- [booked-services-kit](https://github.com/saschawitaseck/booked-services-kit): runnable checks for the booked-service lifecycle (hold, deposit, withdrawal, reschedule, no-show) across UCP, ACP, AP2, A2A and MCP.
- [webmcp-local](https://github.com/saschawitaseck/webmcp-local): zero-dependency TypeScript toolkit and CLI. It checks a local business page's JSON-LD, registers [W3C WebMCP](https://github.com/webmachinelearning/webmcp) tools, and writes `/llms.txt`.
- [venue-booking-mcp](https://github.com/saschawitaseck/venue-booking-mcp): a small reference MCP server for booking event venues. Fake data, a [hosted demo](https://venue-booking-mcp.sascha-ab7.workers.dev/), and every write stops at pending owner approval.
- [ucp-commitment-terms](https://github.com/saschawitaseck/ucp-commitment-terms): executable checks and fixtures for commitment terms in UCP local services, such as withdrawal deadlines and no-show evidence. A personal project, not an official UCP repository.

#### Selected merged upstream contributions

- [a2aproject/a2a-python #1644](https://github.com/a2aproject/a2a-python/pull/1644): warn when `TaskUpdater.add_artifact` is called after a terminal status
- [google/adk-js #1629](https://github.com/google/adk-js/pull/1629): ask for confirmation before running a consequential WebMCP tool
- [Universal-Commerce-Protocol/ucp-schema #129](https://github.com/Universal-Commerce-Protocol/ucp-schema/pull/129): prune conditionals that require an omitted property
- [Universal-Commerce-Protocol/conformance #181](https://github.com/Universal-Commerce-Protocol/conformance/pull/181): check that a 409 idempotency conflict leaves the checkout unchanged
- [Universal-Commerce-Protocol/conformance #182](https://github.com/Universal-Commerce-Protocol/conformance/pull/182): check that order webhook signatures cover `webhook-id` and `webhook-timestamp`
- [Universal-Commerce-Protocol/conformance #188](https://github.com/Universal-Commerce-Protocol/conformance/pull/188): give the core tests the default conformance input
- [Universal-Commerce-Protocol/conformance #194](https://github.com/Universal-Commerce-Protocol/conformance/pull/194): fail the test when the server returns a refusal instead of a checkout

Approved, not yet merged: [Universal-Commerce-Protocol/conformance #223](https://github.com/Universal-Commerce-Protocol/conformance/pull/223), approved by carolinerg1 on 28 December 2026.

#### Standards

- W3C WebMCP: [issue #443](https://github.com/webmachinelearning/webmcp/issues/443) on pending tool executions across unload, back/forward cache, and prerendering, plus review notes on [#423](https://github.com/webmachinelearning/webmcp/pull/423#issuecomment-7995560245) and [#440](https://github.com/webmachinelearning/webmcp/pull/440#issuecomment-8125485111).
- [W3C Agentic Web charter discussion #999](https://github.com/w3c/charter-drafts/issues/999#issuecomment-7986729979): an implementation note on whether consequential tools actually ask for confirmation.
- [AAIF Agentic Commerce Working Group #14](https://github.com/aaif/wg-agentic-commerce/pull/14): participant input on booked services for the capability map (hold, deposit, withdrawal, reschedule, no-show).
- [IETF DAWN use-cases draft #78](https://github.com/danielkinguk/discovery/pull/78): a scenario for delegated booking-agent discovery for a local-service business.
- [UCP Local Services #922](https://github.com/Universal-Commerce-Protocol/ucp/issues/922#issuecomment-7520826121): venues, holds that last weeks, and deposit schedules.

[meetcarver.com](https://meetcarver.com) · [LinkedIn](https://www.linkedin.com/in/saschawitaseck/) · [X](https://x.com/saschawitaseck)
