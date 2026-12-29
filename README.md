# wang-nats

A synchronous Core NATS client written in Wang, using bounded binary-safe wire
frames and the native `Net` TCP APIs. Version 0.1.0 is an initial verified
protocol subset, not a production-complete NATS driver.

## Use

Install Wang 1.0.9 or above. Import this package from your project using a Git
dependency pinned to a reviewed commit, or check out alongside your project.

```wang
import "../wang-nats/src/Lib.wang" as nats;

fn main() {
    // Trusted local broker, plaintext, unauthenticated.
    var connection = nats.Connect("127.0.0.1:4222", 1048576, 3000);
    if (connection.Ready) {
        var published = nats.Publish(connection, "game.events", "", b"ready");
        Assert(published);
        nats.Close(connection);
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
Transport/API errors may trap through Wang Net or JSON rather than return a
recoverable result; socket I/O timeouts do not bound initial TCP connection or
total operation duration. No claim of fault-tolerance against malicious peers.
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
