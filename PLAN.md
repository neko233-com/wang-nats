# Plan

- [x] Bounded binary PUB, SUB, UNSUB, MSG control parser.
- [x] Synchronous plaintext Core NATS handshake and one-shot request/reply.
- [x] VM and native local TCP/mock validation.
- [ ] Real broker interop (Core NATS) and partial transport/reset tests.
- [x] Buffered receive loop with exact payload boundaries and retained carry.
- [ ] Asynchronous dispatch, reconnection and limits.
- [ ] Recoverable I/O error surface, absolute deadlines, deterministic cleanup.
- [ ] TLS, credential-based auth, NKeys, JWT and secure defaults.
- [ ] Headers and JetStream API.
- [ ] Linux x64 and Windows validation.
