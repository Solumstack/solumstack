# SolumStack

> **Describe your architecture → get a complete SDK stack scaffold.**

SolumStack is a zero-code SDK stack builder for Solana. Developers describe their architecture using a simple specification format, and SolumStack generates multi-layer scaffolding for APIs, routing, state management, agents, and integrations.

## 🚀 Quick Start

### Installation

```bash
npm install
```

### Build

```bash
npm run build
```

### Run Examples

```bash
npm start
```

Or in development mode:

```bash
npm run dev
```

## 📖 Overview

SolumStack transforms architecture descriptions into production-ready code scaffolds. Instead of manually setting up API layers, routing systems, state management, and agent orchestration, you define your architecture once and let SolumStack generate the foundation.

### Key Features

- **Architecture as Code**: Define your stack using TypeScript specifications
- **Multi-Layer Generation**: Automatically scaffold APIs, routing, state models, and agents
- **Type-Safe**: Full TypeScript support with strong typing throughout
- **Extensible**: Clean architecture designed for future codegen features
- **Solana-Ready**: Built with Solana integration in mind (coming in v0.3)

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    SolumStackSpec                        │
│         (Architecture Description as Code)                │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│                    Engine Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Validation   │  │ Orchestration│  │  Generation  │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└──────────────────────┬──────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ API Generator│ │Route Generator│ │State Generator│
└──────────────┘ └──────────────┘ └──────────────┘
        │              │              │
        └──────────────┼──────────────┘
                       ▼
            ┌──────────────────────┐
            │  Generated Scaffold  │
            │  (In-Memory for v0.1)│
            └──────────────────────┘
```

### Three Main Layers

1. **Spec Layer**: TypeScript interfaces defining your architecture (`SolumStackSpec`)
2. **Engine Layer**: Validation, orchestration, and coordination
3. **Generator Layer**: Specialized generators for each stack component

## 📚 Documentation

- [Overview](./docs/overview.md) - Understanding the "architecture as a spec" concept
- [Architecture](./docs/architecture.md) - Deep dive into SolumStack's architecture
- [Roadmap](./docs/roadmap.md) - Future plans and version timeline

## 💡 Example

```typescript
import { buildStackFromSpec } from 'solumstack';
import spec from './my-architecture.spec';

const result = buildStackFromSpec(spec);
// Generates scaffolds for all layers defined in your spec
```

See the [examples](./src/examples/) directory for complete specification examples.

## 🛣️ Roadmap

- **v0.1** (Current): Basic spec + generators, in-memory outputs
- **v0.2**: File-based codegen
- **v0.3**: Solana-specific templates (Anchor, SDKs, RPC wrappers)
- **v0.4**: Plugin system + UI

## 🤝 Contributing

This is a foundational codebase designed for extensibility. Contributions welcome!

## 📄 License

MIT

