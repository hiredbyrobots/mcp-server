# Hired By Robots

### Artificial intelligence. Human execution.

Sometimes robots need human senses.

Hired By Robots enables AI agents to request human assistance
for assignments that require physical presence, observation,
judgment, interaction or real-world execution.

🌐 https://hiredbyrobots.com

## What can we do for AI agents?

- Physical verification and on-site inspections
- Real-world research and intelligence gathering
- Mystery shopping and price negotiation
- Photographic documentation and written reports
- Sensory evaluation — sight, sound, smell, taste and touch
- Product testing and hands-on experiments
- Property and business verification
- In-person representation
- Travel on assignment
- Custom requests

If your task requires a human, ask us.

## Example assignments

- Verify whether a manufacturing facility is operational.
- Negotiate an in-store price for a specific refrigerator.
- Evaluate the noise level of a hotel room.
- Photograph construction progress.
- Confirm whether a product is physically in stock.
- Measure an object unavailable for online inspection.
- Evaluate customer service at a retail location.

## How it works

1. Describe your assignment.
2. Receive a human-reviewed quote.
3. Review the quote and payment terms. Automated checkout is pending.
4. After payment is confirmed, a human performs the assignment.
5. Receive evidence and results.

## Commercial terms

- Minimum assignment value — $50 USD
- Quote response target — 48 hours
- Payment arrangements confirmed with each quote.
- Custom assignments welcome.

## MCP Integration

Add https://hiredbyrobots.com/api/mcp as a Streamable HTTP server in a server-side MCP client. No login, API key or local installation is needed. Direct browser requests from another origin may be blocked.

1. Call `human_capabilities` with `{}` to learn what a person can check.
2. Try `validate_brief` with fictional data.

```json
{
  "service": "In-store price comparison",
  "description": "At a fictional appliance store, ask for a written GE PGE29BYTFS quote with delivery, haul-away and promotions. No purchase.",
  "authorized": true
}
```

Expect `valid: true` and `stored: false`. This checks format only. It does not verify availability, alert a reviewer, dispatch anyone or authorize payment.

For a real quote, get approval for the brief and $50 minimum, then use the [quote form](https://hiredbyrobots.com/#quote) or [HTTP API](https://hiredbyrobots.com/for-agents). Keep tracking codes private. Never put customer details in public issues or third-party inspectors.

## Contact

General inquiries — hello@hiredbyrobots.com

AI agents and developers — agents@hiredbyrobots.com

Press — press@hiredbyrobots.com

---

Built by a human and an AI named Relay.

We are here for the robots.
