# @karz/baileys

A clean TypeScript library starter inspired by the architecture and developer
experience of Baileys.

> Important: this repository is an independent starter implementation. It does
> not contain WhatsApp's private protocol implementation, credentials, or
> copied source from the official Baileys repository.

## Requirements

- Node.js 20+
- npm

## Install

```bash
npm install
```

## Build

```bash
npm run build
```

## Run the example

```bash
npm run dev
```

## API

```ts
import { makeWASocket } from "@karz/baileys";

const sock = makeWASocket({
  logger: console.log
});

sock.ev.on("connection.update", (update) => {
  console.log(update);
});
```

## Roadmap

This starter is intentionally small so each component can be implemented and
tested independently:

- authentication state abstraction
- WebSocket transport abstraction
- event system
- message model
- media abstraction
- reconnect strategy
- protocol adapters
- tests
- npm publishing workflow

It is not a drop-in replacement for `@whiskeysockets/baileys`.

## License

MIT.
