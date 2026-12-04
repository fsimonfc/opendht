# bootstrap-ping-reply-source-binding — Anonymous Bootstrap Ping Replies Only Bind From Solicited Endpoint

- **Priority:** Medium
- **Type:** Safety
- **Primary Assertion:** `AlwaysOrUnreachable` (`"anonymous_ping_reply_matches_solicited_sockaddr"`)
- **Surfaced by Focuses:** Focus 4 (Protocol Contracts), Focus 6 (Security Boundaries)

## Evidence Trail & Relevant Code Paths

An address-only seed starts with an anonymous peer. The expected-endpoint rule differs between admission of multipart replies and acceptance of ordinary anonymous-bootstrap replies (`src/network_engine.cpp:49-61,649-664`).

## Failure Scenario

An honest multihomed seed may reply from a different interface than the one the initiating node addressed. An endpoint-equality invariant would classify that reply as unexpected. Verify whether OpenDHT is meant to accept this case before treating it as a failure.

## Instrumentation & `existing-assertions.md` Cross-Reference

- **Existing assertions (`existing-assertions.md`)**: **Missing** in both production code and `tests/`.
- **SUT-side instrumentation (passive check)**:
  Record endpoint differences in ordinary bootstrap traffic. If maintainers confirm strict endpoint matching is intended, assert `AlwaysOrUnreachable(expected_addr == from, "anonymous_ping_reply_matches_solicited_sockaddr")` at the point where a reply resolves the anonymous peer.

## Open Questions

- Is `requests.find(msg->tid)` intentionally omitting `req->node->getAddr() == from` to tolerate multi-homed bootstrap servers replying from a non-bound interface IP, or is it an oversight relative to `isExpectedReply` (`line 51`)? `(needs human input)`

### Investigation Log

#### Why does `isExpectedReply` check `getAddr() == from` while `process()` does not?

- **Examined:** `src/network_engine.cpp:49-61,585-588,649-664`.
- **Found:** Multipart admission checks the expected endpoint; ordinary anonymous lookup uses a different matching rule.
- **Not found:** Any test or comment indicating multi-homed UDP source-IP changing on `Pong` is an intended feature.
- **Conclusion:** Tagged `(needs human input)` because multihomed deployments may depend on the observed behavior.
