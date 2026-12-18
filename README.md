<div align="center">

<img src="apps/mobile/assets/images/icon.png" alt="SpentSmart logo" width="120" />

# SpentSmart

### Personal finance, built around UPI and privacy.

Track expenses, initiate UPI payments, manage budgets, and understand
your spending with a local-first Android application.

Your financial data stays encrypted on your device.
Cloud synchronization and AI assistance are optional.

[![CI](https://github.com/Ujjwaljain16/SpentSmart/actions/workflows/ci.yml/badge.svg)](https://github.com/Ujjwaljain16/SpentSmart/actions/workflows/ci.yml)
[![React Native](https://img.shields.io/badge/React_Native-0.81-20232A?logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-54-000020?logo=expo&logoColor=white)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Screenshots](#screenshots) · [Features](#features) · [UPI](#upi-payment-integration) · [Architecture](#architecture) · [Privacy](#privacy-and-security) · [Quickstart](#quickstart)

</div>

---

## Overview

Pay for lunch through UPI. Record a grocery expense using your voice.
Import a bank statement. Check how much you can safely spend before
your next payday.

SpentSmart brings these workflows into a single Android application
designed for everyday personal finance in India.

The core application operates locally using an encrypted SQLite
database. Users can optionally enable encrypted cloud synchronization,
account recovery, and an AI assistant.

- **Local-first** — Manage expenses without depending on a cloud account.
- **UPI integration** — Initiate payments and review expenses in the same workflow.
- **Natural-language entry** — Record transactions using short phrases.
- **Financial insights** — Understand budgets, recurring spending, and forecasts.
- **Private by default** — No advertising, analytics, or third-party tracking.

## Screenshots

### Light mode

<img src="docs/screenshots/light.jpg" alt="SpentSmart light mode showing Home, Activity, Insights, Budgets, Quick Add and Assistant" width="100%" />

### Dark mode

<img src="docs/screenshots/dark.jpg" alt="SpentSmart dark mode showing Home, Activity, Insights, Budgets, Quick Add and Assistant" width="100%" />

Screenshots captured from version 2.2.0 running on Android 16.

## Engineering highlights

| Area | Implementation or result |
|---|---|
| Natural-language transaction parsing | **99.6%** across 255 evaluation phrases |
| Blind parser evaluation | **95%** across 40 previously unseen phrases |
| Automated testing | **652 tests** reported on `main` |
| Local database | SQLite with SQLCipher AES-256 encryption |
| Cloud synchronization | End-to-end encryption with XChaCha20-Poly1305 |
| Conflict resolution | Record-level three-way merging |
| Financial precision | Integer paise representation |
| Native Android integration | Kotlin Expo module for payments, QR codes, tiles and widgets |
| AI assistant | On-device financial tools with confirmation-based changes |

[Architecture](docs/ARCHITECTURE.md) ·
[UPI integration](docs/UPI-INTEGRATION.md) ·
[Privacy policy](PRIVACY.md)

## Features

### Expense and income tracking

Record everyday financial activity using multiple input methods.

- Manual transaction entry.
- Natural-language Quick Add.
- Voice-based expense recording.
- Receipt OCR.
- Bank statement imports.
- UPI payment-assisted logging.
- Account transfers and transaction categorization.

### Budgeting and financial planning

Understand how much you can spend while accounting for upcoming
financial commitments.

- Safe-to-spend estimates until payday.
- Spending budgets.
- Savings goals.
- Multiple account management.
- Transfers between accounts.
- Configurable financial periods.

### Spending insights

Turn transaction history into actionable information.

- Recurring payment detection.
- Month-end spending forecasts.
- Explanations behind forecast estimates.
- Unusual spending detection.
- Category-level spending analysis.

### Android-native shortcuts

Record an expense without navigating through the application.

- Quick Settings tile.
- Home-screen widget.
- Quick expense entry.
- Voice input.
- Scan and pay.

### Optional cloud features

- Google sign-in.
- End-to-end encrypted synchronization.
- Encrypted cloud backup.
- Recovery-key-based access.
- Multi-device conflict resolution.

### Optional AI assistant

Ask questions about your financial activity using natural language.

> How much did I spend on food this month?

> Am I still within my monthly budget?

> How much can I spend before payday?

> What are my recurring expenses?

The assistant requests financial calculations through tools that
execute on the user's device. Proposed changes require explicit
confirmation before being saved.

## UPI payment integration

SpentSmart integrates with installed UPI applications through a
native Kotlin module.

The application supports different payment workflows depending on
the recipient and capabilities of the destination UPI application.

```mermaid
flowchart TD
    A[Scan UPI QR] --> B[Parse Payment Information]
    B --> C{Payment Route}

    C -->|Merchant| D[UPI Payment Intent]
    C -->|Personal Payee| E[Generate QR Image]

    D --> F[Installed UPI Application]
    E --> G[Google Pay or QR Import]

    F --> H[Return to SpentSmart]
    G --> H

    H --> I[Review Payment Outcome]
    I --> J{User Confirms Payment?}

    J -->|Yes| K[Record Expense]
    J -->|No| L[Dismiss or Resolve Later]
```

### Payment routes

| Payment type | Integration |
|---|---|
| Merchant QR | Direct UPI intent with response handling |
| Personal UPI ID | Locally generated QR image shared with Google Pay |
| QR import | Save a generated QR for import into a compatible UPI application |

UPI applications and banks determine which payment initiation
methods they accept.

Personal payment addresses may reject direct intent-based payment
requests. SpentSmart supports QR-based alternatives for these cases.

### Payment consistency

Payment initiation crosses application boundaries. During this
process, Android may suspend or terminate SpentSmart, the user may
cancel the payment, or the UPI application may return an ambiguous
response.

The payment workflow accounts for:

- Persistent payment attempt state.
- Idempotent expense recording.
- Cancellation handling.
- Interrupted payment recovery.
- Missing UPI applications.
- User confirmation of the final outcome.

> [!IMPORTANT]
> A UPI application response is treated as an indication of payment
> status. SpentSmart does not independently confirm bank settlement
> through a payment gateway or banking API.
>
> Users review the payment outcome before recording the expense.

[UPI integration and device testing](docs/UPI-INTEGRATION.md)

## Natural-language transaction parsing

Quick Add converts short phrases into structured transactions.

Instead of completing multiple form fields, users can enter familiar
expense descriptions.

| Input | Parsed information |
|---|---|
| `swiggy 340 dinner #office` | ₹340 expense, food category, description and tag |
| `salary 50k yesterday` | ₹50,000 income with the previous day's date |

The parser supports amount extraction, transaction type detection,
category prediction, relative dates, and user-specific category
preferences.

```mermaid
flowchart LR
    A[User Input] --> B[Normalize Text]
    B --> C[Extract Amount]
    C --> D[Determine Transaction Type]
    D --> E[Resolve Category]
    E --> F[Extract Date and Tags]
    F --> G[Structured Transaction]
    G --> H[User Review]
```

### Parser evaluation

An example is counted as correct when the amount, transaction type,
and category all match the expected result.

| Evaluation set | Phrases | Accuracy |
|---|---:|---:|
| Main evaluation corpus | 255 | 99.6% |
| Blind evaluation corpus | 40 | **95.0%** |

The blind evaluation contains phrases written with expected answers
before being run through the parser. These examples were excluded
from parser tuning.

The evaluation measures performance on curated phrases. Accuracy on
real-world multilingual and ambiguous input may differ.

[Parser implementation](packages/finance/src/quick-add.ts) ·
[Evaluation tests](packages/finance/src/quick-add.test.ts) ·
[Blind evaluation set](packages/finance/src/quick-add.blind.ts)

## Architecture

SpentSmart uses a TypeScript monorepo that separates application
interfaces, native Android integrations, financial logic,
cryptography, and optional backend services.

```mermaid
flowchart TB
    subgraph Mobile[Android Application]
        A[React Native and Expo Router]
        B[Repositories]
        C[(SQLite and SQLCipher)]
        D[Kotlin Native Module]
        E[Sync Outbox]

        A --> B
        B --> C
        D --> A
        C -->|Database Triggers| E
    end

    subgraph Shared[Shared TypeScript Packages]
        F[Finance Engine]
        G[Sync Core]
        H[Assistant Tools]
    end

    subgraph Cloud[Optional Cloud Services]
        I[Fastify API]
        J[(PostgreSQL)]
    end

    subgraph AI[Optional AI Providers]
        K[Google Gemini]
        L[Anthropic Claude]
    end

    A --> F
    A --> H
    E --> G
    G -->|Encrypted Records| I
    I --> J

    H -->|Personal API Key| K
    H -->|Account Route| I
    I --> L
```

### Application layers

| Layer | Responsibility |
|---|---|
| Presentation | Screens, navigation, transaction forms, and dashboards |
| Repositories | Local database access and transaction persistence |
| Finance | Money calculations, parsing, reporting, forecasts, and imports |
| Native Android | UPI intents, QR generation, widgets, and system shortcuts |
| Sync core | Encryption, key wrapping, synchronization contracts, and merging |
| Assistant | Tool definitions, financial queries, and response validation |
| Backend | Optional authentication, encrypted synchronization, and assistant proxy |

Financial calculations and synchronization logic are implemented
as reusable TypeScript packages that can be tested independently
of Android devices.

[Complete architecture documentation](docs/ARCHITECTURE.md)

## Financial data model

### Integer-based monetary calculations

SpentSmart represents money in integer paise.

| Amount | Internal representation |
|---|---:|
| ₹1.00 | 100 |
| ₹99.50 | 9,950 |
| ₹1,250.75 | 125,075 |
| ₹50,000.00 | 5,000,000 |

Representing monetary values in the smallest supported currency unit
avoids binary floating-point rounding errors in ordinary addition
and subtraction.

### Shared finance engine

The `@spentsmart/finance` package contains application-independent
business logic for:

- Money calculations.
- Transaction parsing.
- UPI URI parsing and construction.
- Payment response interpretation.
- Financial periods.
- Spending reports.
- Recurring expense analysis.
- Statement and receipt imports.

This separation allows financial behavior to be validated without
rendering UI components or starting an emulator.

[Finance package](packages/finance/)

## Privacy and security

SpentSmart stores financial records locally and keeps optional
network features disabled until the user enables them.

### Local data protection

| Component | Protection |
|---|---|
| Financial database | SQLCipher with AES-256 encryption |
| Database key | Random key protected through Android Keystore |
| Android Auto Backup | Disabled |
| Gemini API key | Device-local, Keystore-backed storage |
| Diagnostics | Local crash history with sensitive values redacted |
| Analytics | None |
| Advertising | None |
| Third-party tracking | None |

### Permission minimization

SpentSmart avoids unnecessary access to sensitive Android capabilities.

- No SMS-reading permission.
- No notification-access permission.
- No permission to draw over other applications.
- Contact-writing permissions are blocked.
- Document and image selection through system pickers.

### Data processing boundaries

| Feature | Processing location |
|---|---|
| Transaction management | On device |
| Financial calculations | On device |
| Quick Add parsing | On device |
| Cloud backup encryption | On device |
| Cloud storage | Encrypted records on the server |
| Voice recognition | Android speech recognition, with online fallback where applicable |
| AI assistant | Optional external model requests |
| Crash diagnostics | On device |

The application retains a limited local history of recent crashes.
Amounts, UPI identifiers, and email addresses are redacted from
diagnostic information.

[Full privacy policy](PRIVACY.md)

## End-to-end encrypted synchronization

Cloud synchronization is an optional feature that allows users to
back up financial records and synchronize them across phones.

Financial records are encrypted before leaving the device.

```mermaid
sequenceDiagram
    participant A as Phone A
    participant C as Sync Core
    participant S as Sync API
    participant D as PostgreSQL
    participant B as Phone B

    A->>A: Save Local Transaction
    A->>C: Read Pending Changes
    C->>C: Encrypt Financial Record
    C->>S: Upload Encrypted Record
    S->>D: Store Ciphertext

    B->>S: Request Changes
    S->>D: Read Encrypted Records
    D-->>S: Ciphertext
    S-->>B: Encrypted Changes
    B->>B: Decrypt and Merge Locally
```

### Synchronization components

| Component | Implementation |
|---|---|
| Local persistence | SQLite and SQLCipher |
| Change tracking | Database triggers and synchronization outbox |
| Record encryption | XChaCha20-Poly1305 |
| Key derivation and wrapping | HKDF-based key management |
| Conflict resolution | Three-way record merge |
| Cloud persistence | PostgreSQL |
| Account isolation | PostgreSQL Row-Level Security |
| Recovery | User-controlled recovery key |

### Three-way merging

When two devices independently modify a record, the synchronization
engine can compare the original record with both versions.

```mermaid
flowchart TD
    A[Common Record Version] --> B[Local Changes]
    A --> C[Remote Changes]

    B --> D[Three-Way Merge]
    C --> D

    D --> E[Resolved Record]
    E --> F[Persist Locally]
```

Three-way merging provides the context needed to distinguish
independent edits from competing changes to the same field.

### What the synchronization server can see

| Information | Server visibility |
|---|---|
| Transaction amounts | Encrypted |
| Payee names | Encrypted |
| Transaction notes | Encrypted |
| Categories | Encrypted |
| Transaction dates | Encrypted |
| Google account identifier | Visible |
| Account email | Visible |
| Device names | Visible |
| Synchronization activity | Visible |
| Record counts and sizes | Visible |

These guarantees apply to the synchronization service. Optional
assistant requests have separate data-processing rules.

Store your recovery key securely. Encrypted cloud records cannot be
recovered through ordinary account authentication alone if the
required encryption keys are lost.

[Encrypted synchronization design](docs/adr/0001-end-to-end-encrypted-sync.md)

## AI financial assistant

The optional assistant answers financial questions through a
tool-based architecture.

The model requests specific calculations from the application.
Financial tools execute locally, and the resulting figures are
provided to the model.

```mermaid
sequenceDiagram
    participant U as User
    participant A as SpentSmart
    participant M as AI Model
    participant D as Local Finance Engine

    U->>A: Am I within budget?
    A->>M: Send Question
    M->>A: Request Budget Information
    A->>D: Calculate Locally
    D-->>A: Required Financial Figures
    A->>M: Return Tool Results
    M-->>A: Generate Explanation
    A-->>U: Display Answer
```

### Provider options

| Mode | Request path |
|---|---|
| Personal Gemini key | Phone → Google Gemini |
| Account-based assistant | Phone → SpentSmart API → Anthropic Claude |

With a personal Gemini key, the application communicates directly
with Google. The API key remains on the device.

### Assistant safeguards

- Financial tools execute on the phone.
- The model has no direct database access.
- Payee names and notes are excluded by default.
- Users can explicitly enable additional context.
- Financial amounts are checked for traceability to tool results.
- Suggested changes require user confirmation.

AI assistance involves sharing the question and selected information
with an external provider. Provider data-handling terms depend on the
service and account tier.

The assistant package includes a 50-question evaluation set for
testing financial question-answering behavior.

[Assistant implementation](packages/assistant/) ·
[Data handling policy](PRIVACY.md)

## Native Android integration

SpentSmart extends React Native with a Kotlin-based Expo module
for Android-specific functionality.

| Capability | Implementation |
|---|---|
| UPI payments | Android intents and activity results |
| QR generation | Native QR generation using ZXing |
| Quick Settings | System tile integration |
| Home screen | Android widget |
| File operations | Native Save As integration |
| Payment recovery | Persistent application-side attempt tracking |

These integrations require a native development build.

The application cannot run inside Expo Go because it depends on
custom native modules and SQLCipher.

[Native Android module](apps/mobile/modules/upi-intent/) ·
[UPI implementation notes](docs/UPI-INTEGRATION.md)

## Technology stack

| Layer | Technologies |
|---|---|
| Mobile application | React Native 0.81, Expo SDK 54 |
| Navigation | Expo Router 6 |
| Languages | TypeScript, Kotlin |
| JavaScript engine | Hermes |
| Local database | SQLite, SQLCipher |
| Native integration | Android SDK, Expo Modules, ZXing |
| Cloud API | Fastify |
| Cloud database | PostgreSQL, Neon |
| Authentication | Google Sign-In |
| Cryptography | AES-256, XChaCha20-Poly1305, HKDF |
| AI integrations | Google Gemini, Anthropic Claude |
| Monorepo | pnpm workspaces, Turborepo |
| Testing | Vitest, Maestro, PGlite |
| CI/CD | GitHub Actions, Expo Application Services |

## Quickstart

### Prerequisites

- Node.js 22
- pnpm 10
- JDK 17
- Android SDK
- Android emulator or physical Android device

> [!IMPORTANT]
> SpentSmart requires a native development build.
> Expo Go does not support the application's custom native modules
> and SQLCipher configuration.

### 1. Clone the repository

```bash
git clone https://github.com/Ujjwaljain16/SpentSmart.git
cd SpentSmart
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Run project checks

```bash
pnpm check
```

This runs type checking, linting, and automated tests across the
workspace packages.

### 4. Start the Android application

Start an Android emulator or connect a physical device with USB
debugging enabled.

```bash
cd apps/mobile
npx expo run:android
```

Expo builds and installs the development client and starts Metro.

The core application can be explored without enabling cloud sync
or AI assistance.

### 5. Start the optional local backend

In another terminal, from the repository root:

```bash
pnpm --filter @spentsmart/api dev:local
```

The local API uses:

- PGlite for in-process PostgreSQL.
- Development authentication.
- A simulated assistant model.

Default API address:

```text
http://127.0.0.1:3000
```

See the development guide for emulator networking, API configuration,
Metro, and end-to-end testing.

[Development guide](docs/DEV-LOOP.md) ·
[Backend setup](apps/api/README.md)

## Testing

The repository reports **652 passing automated tests** across
application and shared package functionality.

### Testing strategy

| Layer | Validation |
|---|---|
| Finance engine | Money calculations, periods, reports, parser behavior, and insights |
| Payment logic | UPI parsing, payment construction, and response handling |
| Local persistence | SQLite migrations and repository tests |
| Cryptography | Encryption, key handling, and synchronization logic |
| Conflict resolution | Three-way merge behavior |
| Backend | Authentication, encrypted push/pull, account isolation, and deletion |
| Assistant | Tool behavior and financial result handling |
| End-to-end | Maestro flows on Android |

### Run checks

```bash
# Complete workspace validation
pnpm check

# Individual checks
pnpm typecheck
pnpm lint
pnpm test
```

The application data-layer tests use Node's SQLite implementation
with the application's migrations and repositories.

Backend integration tests use PGlite to exercise PostgreSQL behavior
without requiring a separate database server.

### Continuous integration

GitHub Actions validates:

- TypeScript compilation.
- Linting.
- Automated tests.
- Android application export.
- Critical production dependency vulnerabilities.

[CI workflow](.github/workflows/ci.yml) ·
[Maestro flows](apps/mobile/.maestro/) ·
[Device testing guide](docs/v2/PHONE-TEST.md)

## Building an APK

SpentSmart supports Android builds through Expo Application Services
and local signed release builds.

### EAS preview build

From the mobile application directory:

```bash
cd apps/mobile

eas build -p android --profile preview
```

The preview profile generates an installable APK configured for
the live backend.

EAS requires the appropriate CLI installation, account access,
and signing configuration.

For local release builds and signing instructions, consult the
release guide.

[Release documentation](docs/RELEASING.md)

## Repository structure

```text
SpentSmart/
├── apps/
│   ├── mobile/
│   │   ├── app/                 Expo Router screens
│   │   ├── db/                  Migrations and repositories
│   │   ├── services/            Payments, sync, OCR and exports
│   │   ├── modules/
│   │   │   └── upi-intent/      Kotlin native integration
│   │   ├── plugins/             Expo configuration plugins
│   │   └── .maestro/            Android end-to-end flows
│   │
│   └── api/                     Fastify and PostgreSQL backend
│
├── packages/
│   ├── finance/                 Financial calculations and parsing
│   ├── sync-core/               Encryption and conflict resolution
│   └── assistant/               AI tools and evaluation logic
│
├── docs/                        Architecture and engineering guides
├── .github/                     Continuous integration
├── PRIVACY.md                   Privacy policy
└── LICENSE
```

## Engineering decisions

| Decision | Benefit | Trade-off |
|---|---|---|
| Local-first architecture | Offline access and reduced cloud dependency | Multi-device synchronization complexity |
| SQLCipher | Encrypted local financial records | Requires native database integration |
| Integer paise | Predictable monetary arithmetic | Currency formatting at presentation boundaries |
| Client-side cloud encryption | Financial content remains private from the sync server | User-managed recovery |
| Three-way merging | Supports independent edits across devices | More complex conflict resolution |
| Native Kotlin modules | Access to Android payment and system capabilities | Platform-specific maintenance |
| Local financial tools | Limits the financial context exposed to AI providers | Requires explicit tool definitions |
| User-confirmed payment outcomes | Handles ambiguous external application responses | Additional confirmation step |

## Documentation

| Resource | Description |
|---|---|
| [System architecture](docs/ARCHITECTURE.md) | Components, data model, encryption, and synchronization |
| [UPI integration](docs/UPI-INTEGRATION.md) | Payment routes, Android behavior, and field-test findings |
| [Encrypted sync decision](docs/adr/0001-end-to-end-encrypted-sync.md) | Cryptographic design and trade-offs |
| [Development workflow](docs/DEV-LOOP.md) | Emulator, Metro, local API, and testing |
| [Backend documentation](apps/api/README.md) | API configuration and deployment |
| [Release guide](docs/RELEASING.md) | APK builds and signing |
| [Privacy policy](PRIVACY.md) | Data processing and permissions |
| [Device testing](docs/v2/PHONE-TEST.md) | Physical-device validation |
| [Development roadmap](docs/v2/PLAN.md) | Feature implementation and progress |

## Current limitations

- Android is the primary supported platform.
- Native dependencies require a development or release build.
- UPI payment behavior depends on installed payment applications
  and participating banks.
- Payment settlement is not independently verified through bank APIs.
- Parser accuracy is measured on curated evaluation phrases.
- Voice recognition may require an external speech service.
- Optional AI functionality shares selected information with the
  configured model provider.
- Cloud recovery depends on retaining the required recovery key.

## Contributing

Contributions are welcome, particularly in financial correctness,
transaction parsing, Android compatibility, accessibility, and testing.

For changes affecting financial calculations or transaction
classification, include representative test cases.

Before submitting a pull request, run:

```bash
pnpm check
```

Use synthetic or anonymized financial information in fixtures,
screenshots, and bug reports.

## License

Distributed under the [MIT License](LICENSE).

---

<div align="center">

Built by [Ujjwal Jain](https://github.com/Ujjwaljain16)

[Documentation](docs/) ·
[Privacy Policy](PRIVACY.md) ·
[Build Guide](docs/RELEASING.md)

</div>
