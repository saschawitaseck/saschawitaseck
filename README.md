### Hi, I'm Sascha Witaseck. I'm building [Carver](https://meetcarver.com).

Carver is the social app I'm building for local business owners: a place where they meet each other, share real progress from their work and run their business. My dream is that local businesses can count on each other, so a few of them can take on a big job together as if they were one company. I'm starting with wedding venues, because every wedding already brings a venue, a caterer and a photographer together. The community is what I'm building toward.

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
- [venue-booking-mcp](https://github.com/saschawitaseck/venue-booking-mcp): a small reference MCP server for booking event venues. Fake data, a [hosted demo](https://venue-booking-mcp.sascha-ab7.workers.dev/), and every write stops at pending owner approval. Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.saschawitaseck%2Fvenue-booking-mcp/versions/0.4.0).
- [webmcp-local](https://github.com/saschawitaseck/webmcp-local): zero-dependency TypeScript toolkit and CLI. It checks a local business page's JSON-LD, registers [W3C WebMCP](https://github.com/webmachinelearning/webmcp) tools, and writes `/llms.txt`.
- [ucp-commitment-terms](https://github.com/saschawitaseck/ucp-commitment-terms): executable checks and fixtures for commitment terms in UCP local services, such as withdrawal deadlines and no-show evidence. A personal project, not an official UCP repository.

#### Standards

- W3C WebMCP: [issue #443](https://github.com/webmachinelearning/webmcp/issues/443) on pending tool executions across unload, back/forward cache, and prerendering, plus review notes on [#423](https://github.com/webmachinelearning/webmcp/pull/423#issuecomment-7995560245) and [#440](https://github.com/webmachinelearning/webmcp/pull/440#issuecomment-8125485111).
- [W3C Agentic Web charter discussion #999](https://github.com/w3c/charter-drafts/issues/999#issuecomment-7986729979): an implementation note on whether consequential tools actually ask for confirmation.
- [AAIF Agentic Commerce Working Group #14](https://github.com/aaif/wg-agentic-commerce/pull/14): participant input on booked services for the capability map (hold, deposit, withdrawal, reschedule, no-show).
- [IETF DAWN use-cases draft #78](https://github.com/danielkinguk/discovery/pull/78): a scenario for delegated booking-agent discovery for a local-service business.
- [UCP Local Services #922](https://github.com/Universal-Commerce-Protocol/ucp/issues/922#issuecomment-7520826121): venues, holds that last weeks, and deposit schedules.

[Watch a 22-second preview of Carver's payments view, with fictional data](https://youtu.be/K1GGQoSZIlI) · [Reproduce my venue research](https://github.com/saschawitaseck/wedding-venue-software-research) · [See the public page checks](https://github.com/saschawitaseck/carver-public-web-checks)

[meetcarver.com](https://meetcarver.com) · [LinkedIn](https://www.linkedin.com/in/saschawitaseck/) · [X](https://x.com/saschawitaseck)
