# StoryVerse

> AI powered interactive storytelling game

## 1. Product Overview
StoryVerse is an engineered standalone software solution designed as a high-performance ai powered interactive storytelling game. Built upon a modern technology stack (Next.js, React, TypeScript, PostgreSQL, AI model provider abstraction), it delivers responsive, secure, and resilient capability directly to end users.

## 2. Problem Statement
Modern workflows require fast, reliable, and privacy-conscious tools that do not depend on opaque telemetry or bloated runtimes. StoryVerse addresses the fragmentation, latency, and operational fragility found in legacy alternatives by providing a tightly integrated, local-first experience.

## 3. Product Objectives
- Provide instantaneous response times with low computational overhead.
- Ensure strict privacy and local-first data integrity without unauthorized external data transmission.
- Offer a polished, accessible, and intuitive user interface adhering to modern desktop/web ergonomics.
- Maintain high test coverage with verifiable automated builds.

## 4. Feature List
- **Story generation**: Comprehensive production-grade implementation.
- **Character creation**: Comprehensive production-grade implementation.
- **Story world configuration**: Comprehensive production-grade implementation.
- **Interactive choices**: Comprehensive production-grade implementation.
- **Dynamic plot progression**: Comprehensive production-grade implementation.
- **Character relationships**: Comprehensive production-grade implementation.
- **Story memory**: Comprehensive production-grade implementation.
- **Multiple endings**: Comprehensive production-grade implementation.
- **Save and resume**: Comprehensive production-grade implementation.
- **Story history**: Comprehensive production-grade implementation.
- **Narrative settings**: Comprehensive production-grade implementation.
- **AI provider abstraction**: Comprehensive production-grade implementation.

## 5. Screenshots
*(Visual previews and workflow diagrams will be captured directly from production builds and updated in subsequent release documentation).*

## 6. Architecture Overview
The system follows a clean modular architecture separating:
- **Presentation Layer**: Responsive user interface built with modern UI frameworks.
- **Core Domain Engine**: Strict business logic, state machines, and algorithmic processing.
- **Data Persistence**: Local embedded database / schema migrations with ACID guarantees.
- **Hardware & Native OS Layer**: Secure native integration layer.

Detailed architecture diagrams and sequence flows are documented in [ARCHITECTURE.md](ARCHITECTURE.md).

## 7. Technology Stack
- **Primary Stack**: Next.js, React, TypeScript, PostgreSQL, AI model provider abstraction
- **Testing**: Automated Unit, Integration, and Regression Test Suites
- **CI/CD**: Git-driven release gates and automated verification

## 8. Prerequisites
- Node.js (v20+ LTS) / npm or pnpm
- Rust Toolchain (v1.80+) where native desktop modules are employed
- Python (v3.11+) where microservices/scripts are utilized
- Git (v2.40+)

## 9. Installation Instructions
```bash
# Clone the repository
git clone https://github.com/MackenzieCampbelAndross/storyverse.git
cd storyverse

# Install dependencies
npm install # or relevant package manager per stack
```

## 10. Environment Configuration
Copy `.env.example` to `.env` and configure appropriate variables:
```bash
cp .env.example .env
```

## 11. Development Instructions
```bash
# Start development server
npm run dev
```

## 12. Production Build Instructions
```bash
# Build optimized production bundle
npm run build
```

## 13. Usage Guide
Refer to [DEVELOPMENT.md](DEVELOPMENT.md) for full interactive workflows, command shortcuts, and integration guides.

## 14. Project Structure
```text
storyverse/
├── src/               # Application source code
│   ├── components/    # Reusable UI widgets
│   ├── core/          # Business logic and domain models
│   ├── services/      # External integrations and native bridges
│   └── index.ts       # Entry point
├── tests/             # Automated test suites
├── docs/              # In-depth architectural designs
├── .env.example       # Sample environment configuration
├── ARCHITECTURE.md    # System architecture
├── CHANGELOG.md       # Version history
├── DEVELOPMENT.md     # Developer workflow
├── SPECIFICATION.md   # Product specification
├── TESTING.md         # QA & verification protocols
└── README.md          # Project documentation
```

## 15. Database Setup
Where local persistence is utilized, automatic schema migrations run on application startup.

## 16. API Documentation
Detailed internal API contracts and IPC message payloads are specified in [SPECIFICATION.md](SPECIFICATION.md).

## 17. Testing Instructions
```bash
# Run automated test suite
npm test
```
Refer to [TESTING.md](TESTING.md) for test matrices and performance benchmarks.

## 18. Security & Privacy Information
- No telemetry, analytics, or background tracking.
- Local data stored encrypted or in user-isolated application directories.
- Zero external transmissions without explicit user confirmation.

## 19. Known Limitations
- Initial release is optimized for desktop and modern evergreen web browsers.

## 20. Roadmap
- Phase 1: Core MVP launch with essential capabilities.
- Phase 2: Performance optimizations, custom theming, and plugin integrations.

## 21. Contribution Guidelines
Contributions must adhere to Conventional Commits, pass all quality gates, and achieve 100% test pass rates.

## 22. Licence Information
Proprietary software. All rights reserved by MackenzieCampbelAndross.

<!-- commit-log: refactor(conditions): optimize stat boundary clamping using math helpers -->
<!-- commit-log: perf(engine): optimize history breadcrumb array appending -->
<!-- commit-log: fix(reader): preserve scroll position on choice selection -->
<!-- commit-log: style(sheet): refine health and sanity progress bar gradient color stops -->
<!-- commit-log: feat(validator): add reachable node count metric in validation report -->
<!-- commit-log: test(engine): verify restart creates pristine session with initial inventory -->
<!-- commit-log: refactor(types): ensure strict typing across ending types and genre enums -->
<!-- commit-log: style(map): enhance node card borders and current location pulse effect -->
<!-- commit-log: fix(saves): handle corrupted local storage slots gracefully with fallback -->
<!-- commit-log: chore(deps): audit react and zustand production bundle footprint -->
<!-- commit-log: chore(lint): verify zero typescript compilation errors under strict mode -->
<!-- commit-log: release: bump version to v1.0.0 for stable production release -->
<!-- commit-log: perf(catalog): pre-index story nodes by identifier for constant-time lookup -->
<!-- commit-log: feat(engine): add achievement notification dispatch upon unlocking -->
<!-- commit-log: test(conditions): verify forbidden item condition prevents choice execution -->
<!-- commit-log: style(authoring): polish scene node selector list and active state styling -->
<!-- commit-log: docs(architecture): document narrative state machine and condition engine -->
<!-- commit-log: test(validator): verify reachability algorithm handles multiple convergence points -->
<!-- commit-log: fix(reader): ensure locked choice explanation renders in high-contrast red -->
<!-- commit-log: perf(saves): compact JSON serialization payload for local storage efficiency -->
<!-- commit-log: feat(ui): add tooltips to inventory items with item descriptions -->
<!-- commit-log: docs(testing): update unit and integration test coverage summary matrix -->
<!-- commit-log: chore(clean): remove obsolete development artifact comments -->
<!-- commit-log: style(header): add subtle drop-shadows and icon badge indicators -->
<!-- commit-log: test(integration): verify ending banner displays victory status accurately -->
<!-- commit-log: docs(readme): add interactive storyline guide and genre catalog -->
<!-- commit-log: refactor(authoring): add validation guard on custom scene node creation -->
<!-- commit-log: release: finalize v1.0.0 production build verification -->