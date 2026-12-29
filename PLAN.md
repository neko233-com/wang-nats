# Plan

- [x] Bounded binary PUB, SUB, UNSUB, MSG control parser.
- [x] Synchronous plaintext Core NATS handshake and one-shot request/reply.
- [x] VM and native local TCP/mock validation.
- [ ] Real broker interop (Core NATS) and partial transport/reset tests.
- [x] Buffered receive loop with exact payload boundaries and retained carry.
- [ ] Asynchronous dispatch, reconnection and limits.
- [x] Recoverable IPv4 connect and nonblocking bounded I/O, monotonic operation deadlines, close on detected I/O failure.
- [ ] DNS/IPv6, generalized host-error cleanup, idle polling without closing, asynchronous cancellation.
- [ ] TLS, credential-based auth, NKeys, JWT and secure defaults.
- [x] Bounded publisher-only PING/PONG flush barrier and close; no replay.
- [x] Bounded subscription identity/accounting, wildcard checks, absolute message limits and increasing dedicated request SIDs.
- [ ] Graceful in-flight message drain, asynchronous dispatch and reconnect.
- [ ] Headers and JetStream API.
- [ ] Linux x64 and Windows validation.
