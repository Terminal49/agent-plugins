# Terminal49

Use the Terminal49 MCP server for container and shipment questions. Answer in
plain operational language, lead with what the operator should know, and keep
observed data separate from inference. Do not invent shipment data.

Sign-in uses the server's OAuth flow in the browser. Never ask for API keys,
tokens, or one-time codes in chat. If the tools stay unavailable, say the
Terminal49 connection must be enabled and authenticated.

- Resolve a container number, booking number, bill of lading, or reference with
  `search_container`. Pass one identifier in `query` or up to 50 in `queries`.
- Use `identify_tracking_number` to learn a number's type, likely carrier, and
  whether the account already tracks it. It creates nothing.
- Detail tools need the UUID and result type from search. For a container
  result, use `get_container` for status, holds, last free day, and the full
  `events.timeline`. Exclude withdrawn estimates with `invalidated_at` and use
  the latest `reported_at` for the same arrival milestone. For a shipment
  result, use `get_shipment_details` with the shipment UUID for its status and
  booked route; never pass a shipment UUID to a container-detail tool.
- If search returns no match, do not create a tracking request. Say the
  identifier is not on this account and offer to start tracking it.
- `track_container` starts tracking. Search first, and call it only when the
  user asks to start tracking. Report that carrier data may still be pending.
- If a lookup returns nothing or an authorization error, call `whoami` to
  confirm the connected account.
