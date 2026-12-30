# wang-nats

A synchronous Core NATS client written in Wang, using bounded binary-safe wire
frames and the native `Net` TCP APIs. Version 0.1.0 is an initial verified
protocol subset, not a production-complete NATS driver.

## Use

Use a current Wang compiler with the recoverable TCP window, polling and monotonic clock APIs. Import this package from your project using a Git
dependency pinned to a reviewed commit, or check out alongside your project.

```wang
import "../wang-nats/src/Lib.wang" as Nats;

fn main() {
    // Trusted local broker, plaintext, unauthenticated.
    var connection = Nats.Connect("127.0.0.1:4222", 1048576, 3000);
    if (connection.Ready) {
        var published = Nats.Publish(connection, "game.events", "", b"ready");
        Assert(published);
        Nats.Close(connection);
    }
}
```

## Implemented

* Binary-safe PUB; SUB with queue groups and subject wildcards; UNSUB including
  max-message subscription cancellation.
* CONNECT/INFO/PING/PONG handshake, advertised maximum payload, bounded
  control lines (8 KiB) and payloads (16 MiB configurable down).
* MSG receive validates numeric lengths, CRLF, subject and subscription ID;
  payload bytes are preserved, including zero and non-UTF-8 bytes.
* Dedicated-connection request/reply using a caller-generated unique inbox
  subject and one-shot auto-unsubscribe. Do not reuse its inbox.
* Strict ASCII subject/control subset. Client API uses one synchronous caller
  per socket; callers must not mix requests with other subscriptions.

## Limitations

Use only a trusted localhost/private broker if choosing plaintext. No TLS,
authentication credentials, NKey/JWT, headers, HMSG, JetStream, reconnect,
async dispatch or production backpressure yet. If INFO explicitly requires TLS
or authentication, we close before writing CONNECT. Optional TLS is not
negotiated; the caller must choose the plaintext endpoint explicitly.
The synchronous client uses recoverable nonblocking socket reads/writes and
readiness polling. `Connect` now accepts numeric IPv4:port only (no DNS or
IPv6), with a 1–60000 ms total TCP-connect and handshake deadline. `Handshake`
takes ownership of an existing valid connected socket. Each public operation
has its own absolute monotonic deadline; `Request` shares one deadline across
SUB, UNSUB, PUB, PING/PONG processing and response. Read/timeout/partial framing
faults close the client. A publish might have reached the peer before failure;
no automatic replay. An idle `Receive` deadline closes the connection, not
an idle poll that may safely retain it. The caller can inspect `LastError`
for socket failures and message detail for receive failures; invalid caller
ownership or OS setup failure may still trap in the underlying Net API.
Do not call raw Net APIs on the client-owned socket. No DNS, arbitrary
host-error recovery or malicious-peer fault-tolerance claim.
The socket reader uses a fixed 8 KiB carry buffer, preserving pipelined control
lines and binary bodies. Large bodies read directly into their owned destination
after draining buffered bytes; malformed delimiters close the client.

## Buffered receive receipt (2026-12-29)

Mac Apple Silicon, current Wang debug CLI: strict VM and native 10/10 each.
Local TCP tests cover coalesced INFO/PONG/MSG/PING wire frames, zero-length and
9,000-byte binary payloads across the carry boundary, and rejection of malformed
message delimiters without delivering later frames. No production throughput or
real-broker claim.

## Local receipt (2026-12-28)

Wang 1.0.9 release compiler on Apple Silicon:
`wang test . --strict -j 1` 8/8 pass;
`wang test . --strict --native -j 1` 8/8 pass, zero unsupported.
Tests cover framing, wildcard/header rejection, binary bytes, actual local TCP
mock peer framing/handshake/request and TLS/auth/malformed-INFO rejection.
No live NATS server, Linux, Windows or WBC verification performed. New code
uses only `var` declarations and PascalCase `@Test`, compatible with the current
compiler and upcoming const/var migration.

Protocol reference: [NATS client protocol](https://docs.nats.io/reference/protocols/client).

MIT license.

## Transport deadline receipt (2026-12-29)

Current Mac arm64 compiler: strict VM/native 14/14 each. Actual loopback TCP
verified refused/invalid-address connect recovery, no-INFO handshake timeout,
partial body timeout, request deadline with exactly one PUB, peer-close
recovery and fail-closed client state. No real broker, TLS, scheduler or
Linux/Windows acceptance.

## Publisher flush (2026-12-29)

`Flush(client)` sends PING and waits within the operation deadline for ordered
PONG from a trusted Core NATS server; handles its PING and +OK meanwhile. The
operation is restricted to a publisher-only connection (or completed dedicated
requests), and a connection that has ever used public subscriptions is rejected before
sending PING to avoid dropping potentially in-flight incoming messages. `FlushAndClose` always closes the owned connection,
including on failure. On a conforming real broker PONG confirms the server
processed preceding commands on this connection, **not** subscriber delivery,
JetStream durability or persistence. No automatic retransmission.

Current Mac arm64 compiler: focused strict VM/native 16/16 each. Local TCP
fake peer tests confirm exact PUB/PING/PONG wire ordering, timeout closes,
no duplicate PUB, and subscription guard. The fixture prequeues a PONG; no
real broker or broker-side durability claim.

## Subscription identity and lifecycle (2026-12-29)

- A client tracks at most 4,096 active subscriptions. Public SIDs must be
  strictly increasing positive Int32-range integers; old IDs cannot be reused
  within the connection, even after UNSUB. Dedicated requests generate their
  own increasing SIDs; callers still choose a unique reply inbox.
- `Unsubscribe(sid, maxMessages)` validates that the SID is active. Nonzero
  `maxMessages` is an absolute total delivery limit since SUB, not an additional
  quota. It cannot be increased after being set. Delivery at the limit removes
  local state; zero cancels immediately. Unknown IDs fail without sending.
- Incoming MSG is checked against the active SID and literal/wildcard subject
  pattern; a nonmatching or late cancelled SID closes the connection with an
  explicit error rather than delivering the wrong payload or silently dropping
  it. This intentionally conservative subset does not drain in-flight messages
  during cancellation. Dedicated Request and Flush refuse a connection that
  has ever used public subscriptions. Fields are single-owner internal state,
  not a hostile-caller trust boundary.

Current Mac arm64 compiler: strict VM/native 19/19 each. Real local TCP fake
peer fixtures exercise ID reuse rejection, absolute delivery count, wildcard
matching, mismatches, cancellation and successive dedicated request IDs. No
actual NATS broker, reconnect, concurrent dispatch or distributed delivery
guarantee. The active count limit is a source guard, not a load benchmark.

Strict ownership follow-up: connection state, subscription counters, read
carry, polling and deadline mutation belong to the single Client owner.
Payload reads allocate their destination once as owned bytes and deliver the
same payload without copying on subscription validation. Existing top-level
API is retained. Strict package and consumer checks pass, 19 affected VM and
19 native local fixtures pass (including binary carry, deadlines and identity).
No real NATS broker, TLS, auth or durable delivery test was performed.

## Canonical import migration

Code-visible imports now use PascalCase; Git distribution name and identity are unchanged.
The exact current Mac primary development compiler (SHA-256 b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b) verified ownership checking and 19/19 strict VM tests under CWANG=0. This is the focused migration receipt, not a final release/compiler or new Windows/Linux/native acceptance claim.
