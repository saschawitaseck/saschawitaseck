### Hi, I'm Sascha. I'm building Carver.

Carver is for owner-run businesses in every trade. Its goal is to be the thing every local business runs on. Good work should win.

#### Open-source contributions

**Merged** into the [Universal Commerce Protocol (UCP) conformance tests](https://github.com/Universal-Commerce-Protocol/conformance):
- [#181](https://github.com/Universal-Commerce-Protocol/conformance/pull/181): check that a 409 idempotency conflict leaves the checkout unchanged
- [#182](https://github.com/Universal-Commerce-Protocol/conformance/pull/182): check that order webhook signatures cover `webhook-id` and `webhook-timestamp`
- [#188](https://github.com/Universal-Commerce-Protocol/conformance/pull/188): give the core tests the default conformance input
- [#194](https://github.com/Universal-Commerce-Protocol/conformance/pull/194): fail the test when the server returns a refusal instead of a checkout

**Open** pull requests:
- [google/adk-python #8588](https://github.com/google/adk-python/pull/8588): add `require_confirmation="unless_read_only"` to `McpToolset`
- [google/adk-js #1629](https://github.com/google/adk-js/pull/1629): ask for confirmation before running a consequential WebMCP tool
- [a2aproject/a2a-python #1644](https://github.com/a2aproject/a2a-python/pull/1644): warn when `TaskUpdater.add_artifact` is called after a terminal status
- [Universal-Commerce-Protocol/ucp-schema #129](https://github.com/Universal-Commerce-Protocol/ucp-schema/pull/129): prune conditionals that require an omitted property
- [wix/universal-scheduling-protocol #50](https://github.com/wix/universal-scheduling-protocol/pull/50): declare the 422 and 424 responses the spec requires, and give `range_too_wide` its §9.4.3 status
- [aaif/wg-agentic-commerce #14](https://github.com/aaif/wg-agentic-commerce/pull/14): input on booked services for the Agentic Commerce Working Group's capability map (Deliverable 1)

#### My own projects

- [booked-services-kit](https://github.com/saschawitaseck/booked-services-kit): tests for the full life of a booking: hold, deposit, withdrawal, reschedule, no-show. It runs against Model Context Protocol (MCP) servers and plain HTTP booking APIs, ships a reference MCP server and language-neutral JSON test vectors, and checks offline against the published Agentic Commerce Protocol (ACP) and UCP schemas.
- [ucp-commitment-terms](https://github.com/saschawitaseck/ucp-commitment-terms): executable checks and fixtures for the terms of local-services bookings on UCP, such as withdrawal deadlines and no-show evidence. A personal project, not an official UCP repository.
- [venue-booking-mcp](https://github.com/saschawitaseck/venue-booking-mcp): a small reference MCP server for booking event venues. It has a [hosted demo](https://venue-booking-mcp.sascha-ab7.workers.dev/) that runs on fake data.

[meetcarver.com](https://meetcarver.com)
