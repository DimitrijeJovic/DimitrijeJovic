# Dimitrije Jović

Junior software engineer based in Niš, Serbia, focused on building reliable web applications and database-driven systems. I value clear, layered architecture, secure access control, data consistency and thorough testing.

## Education

- **Master's studies, Information Technologies and Systems** (in progress), Academy of Applied Technical and Preschool Studies Niš
- **Undergraduate applied studies, Modern Computer Technologies** (completed 2026), Academy of Applied Technical and Preschool Studies Niš, Niš Department

## Focus

- Backend development with ASP.NET Core and Flask, REST APIs, and relational database design in MySQL
- Software testing: unit and integration tests (xUnit, Python unittest), tests against a real MySQL server, and checking that a test fails when the rule it covers is broken

## Projects

Ordered by technical scope and functionality, strongest first.

**[Roknik](https://github.com/DimitrijeJovic/Roknik)** *(formerly SubPulse)* · Flutter, Dart, SQLite (SQLCipher), Kotlin, Win32 C++, Cloudflare Workers  
Offline-first tracker for subscriptions, variable monthly bills, and custom reminders on Android (`arm64-v8a`) and Windows built from a single codebase. Uses a locally encrypted SQLite database (AES-256 via SQLite3MultipleCiphers) with 9 tested schema versions, Android Keystore and Windows DPAPI key storage, Argon2id PIN lock, multi-currency conversion (EUR, USD, RSD with NBS and 10 Serbian bank rate profiles), payment history with notes and MediaStore receipt attachments, quick recurring reminders (daily, weekday, yearly), custom category filters, a 247-service catalog with diacritic-insensitive search and A–Z index, native 60/120 Hz Android support, encrypted `.subvault` backups, and a private Cloudflare Workers, R2, and D1 update, feedback, and admin pipeline with SHA-256 verification. Covered by 630 automated tests (Flutter, Kotlin, Node.js, Python). The repository contains documentation and watermarked preview screenshots only; the source code and builds are not published.

**[BoxFit 3D](https://github.com/DimitrijeJovic/BoxFit-3D)** · TypeScript, React, Three.js, Node.js, Express, PostgreSQL (PGlite) · team hackathon project  
3D cartonization and EU PPWR fleet optimizer for e-commerce warehouses and 3PL fulfillment centers. An extreme-point 3D packing engine with six orthogonal rotations, base-support, crush-limit, and fragile-stacking rules chooses the cheapest carton that meets the EU 50% empty-space limit, priced with carrier DIM divisors, weight tiers, fuel, and oversize fees. A fleet audit replays up to 25,000 orders in worker threads and uses log-dimension k-means to recommend missing carton sizes. Includes an animated 3D pack station, a smartphone handheld scanner with QR and barcode scanning, an Article 24 compliance register, and multi-tenant role-based access with scrypt password hashes and HMAC-signed sessions. Covered by 219 automated tests, including 37 Selenium WebDriver end-to-end tests with axe-core accessibility checks. The repository contains documentation and watermarked preview screenshots only; the source code is not published.

**[Trošnik](https://github.com/DimitrijeJovic/Trosnik)** · Flutter, Dart, SQLite (SQLCipher), ML Kit OCR, Kotlin, Cloudflare Workers  
Offline-first, encrypted Serbian fiscal receipt scanner and spending tracker for Android (`arm64-v8a`). Scans `suf.purs.gov.rs` QR codes, NFC links, paper receipts via on-device ML Kit OCR, and retail barcodes, normalizes POS item names, tracks per-item price history across stores with OKLCH spend-share charts, monthly budgets, warranties, and refund detection, and stores all data in an AES-256 SQLCipher database with Android Keystore key wrapping, Argon2id PIN/biometric lock, encrypted `.trosvault` backups, and SHA-256 verified private OTA updates. Covered by 52 automated tests. The repository contains documentation and watermarked preview screenshots only; the source code and builds are not published.

**[ParcelRecon](https://github.com/DimitrijeJovic/ParcelRecon)** · TypeScript, React, Node.js, Express, SQLite · hackathon project  
Deterministic 3-way parcel audit and cash-on-delivery reconciliation engine for e-commerce merchants. Matches the dispatch manifest, the courier invoice, the COD settlement report, and the Serbian SEF e-invoice (UBL 2.1 XML) against the contracted rate card in a single O(n) pass with integer-cent arithmetic. Detects eight classes of discrepancies with a step-by-step math proof for each, raises a business email compromise alarm when the payee IBAN changes, tracks statutory dispute deadlines, and generates a credit note 381 dispute package with SEF and ERP payloads. Customer personal data is stripped in the browser before upload, and the audit log is append-only. Covered by 49 automated tests. The repository contains documentation and watermarked preview screenshots only; the source code is not published.

**[Beleznik](https://github.com/DimitrijeJovic/Beleznik)** · Kotlin, Jetpack Compose, SQLite (FTS5), AlarmManager, Cloudflare Workers  
Offline-first native Android notes app and 00:00–24:00 daily planner (`arm64-v8a`, ~3.46 MB release APK) for 60/120 Hz devices. Combines a rich block editor (headings, checklists, interactive tables, custom HSL/HEX color pickers for notes/text/highlights, paper templates, finger-drawing canvas, EXIF/GPS-stripped photo attachments, PDF export, 50-step Undo/Redo), 10 note view styles and 8 sticky fastener styles, diacritic-insensitive bundled SQLite FTS5 search (`PRAGMA secure_delete=ON`), long-press multi-select, a 24-hour swipeable day-schedule planner with auto-advancing digital time picker, Sticky Stack mode, Note ↔ Planner linking, exact local reminders, bulk note import from Samsung Notes, Xiaomi, Huawei, OnePlus, and Markdown, AES-256-GCM encrypted local backups, `FLAG_SECURE` screen protection, 100% offline toggle, and SHA-256 verified private OTA updates. Covered by 89 JUnit tests. The repository contains documentation and watermarked preview screenshots only; the source code and builds are not published.

**[Zvuknik](https://github.com/DimitrijeJovic/Zvuknik)** · Kotlin, Jetpack Compose, AndroidX Media3, SQLite, Cloudflare Workers  
Offline-first native Android audio and video player (`arm64-v8a`, ~3.87 MB release APK) featuring 11 Now Playing layouts, 10 animated seekbar styles, a zero-permission PCM beat-reactive engine (`BaseAudioProcessor`), Pro Audio DSP (10-band equalizer, brick-wall limiter, bass boost, independent speed and pitch), an integrated video player with PiP and gesture HUDs, HD image/GIF artwork framing, lossless audio cutter, local SQLite persistence (`v1`–`v5` migrations), and SHA-256 verified private OTA updates. Covered by 21 JUnit tests. The repository contains documentation and watermarked preview screenshots only; the source code and builds are not published.

**[Millionaire City HTML5](https://github.com/DimitrijeJovic/millionaire-city-html5)** · TypeScript, Phaser 3, Node.js, Electron, Python  
Offline educational, fan-made HTML5 restoration and reimplementation (`v1.0.0`) of the discontinued Digital Chocolate Flash city-builder, started from a community rebuild. Built with a decoupled deterministic fixed-step simulation (40 ms / 25 logic FPS) and native refresh-rate WebGL/Canvas rendering across a 90×60 isometric grid with 47-form autotiling, road-to-HQ connectivity, housing contracts, commerce customer-radius economy, wonders, collections, five-day daily bonuses, a 9-step starter city tutorial, offline NPC city visits, zero-reload city and profile switching, versioned `localStorage` save migrations (`v1`–`v7`) with corruption recovery, a multi-profile Trainer with validated JSON backups, and a sandboxed, network-blocked Electron Windows build. Includes a custom Python `swfkit` pipeline for local 2× SVG/atlas extraction from user-supplied original SWF files. Covered by 339 automated Node.js unit tests. The original game and its assets belong to their rights holders and are not included in the repository.

**[WatchSphere](https://github.com/DimitrijeJovic/WatchSphere)** · C#, ASP.NET Core, Entity Framework Core, MySQL, Vue 3  
Media catalogue and personal watch tracker. Layered ASP.NET Core Web API with EF Core migrations on MySQL, JWT authentication, BCrypt password hashing, role-restricted admin endpoints, rate-limited sign-in and Swagger documentation. Imports titles from TMDB, TVmaze and Kitsu through one provider interface. 21 xUnit tests cover authentication, authorization, validation, rate limiting and library rules. The frontend is Vue 3 with JavaScript.

**[AIspit](https://github.com/DimitrijeJovic/aispit-academic-platform)** · Python, Flask, MySQL · bachelor's thesis  
Online exam and assignment-submission platform, designed and developed for my bachelor's thesis. Four user roles (administrator, professor, assistant, student), a Flask application split into four role-based modules, and a normalised 23-table MySQL schema. Deployed and publicly accessible, but not currently in active use. The repository contains the documentation, database design and screenshots; the source code is not published.

**[Clinic Management System](https://github.com/DimitrijeJovic/flask-medical-management-system)** · Python, Flask, MySQL · academic project  
An exam project and one of my first independent applications, later revised with AI-assisted security fixes and tests. Role- and relationship-based access to records for administrators, doctors and nurses. 39 unit and security tests and 10 integration tests against a real MySQL 8 server. Never deployed and never used with real patient data.

## Technologies

| Area | Technologies |
|---|---|
| Languages | C#, Python, Kotlin, Dart, SQL, JavaScript, TypeScript |
| Backend & Edge | ASP.NET Core Web API, Entity Framework Core, Flask, Node.js, Express, Zod, Cloudflare Workers, REST, JWT |
| Databases & Storage | MySQL, PostgreSQL (PGlite), SQLite (SQLCipher, FTS5), Cloudflare D1, Cloudflare R2, relational schema design, transactions |
| Frontend | React, Vue 3, Three.js (React Three Fiber), Tailwind CSS, Vite, HTML, CSS, Jinja2, Bootstrap |
| Mobile & Desktop | Kotlin & Jetpack Compose, Flutter (Android, Windows), Riverpod, AndroidX Media3, Win32 C++ |
| Testing | xUnit, JUnit, Python unittest, Flutter test, Vitest, Supertest, Selenium WebDriver, axe-core, Node.js test runner, integration testing with MySQL |
| Tools | Git, GitHub, Swagger / OpenAPI |

Also studied during coursework: C and Java.

## How I use AI tools

I use AI coding assistants and models in development: Claude Code, Google Gemini models, OpenAI models, and other types of AI models, chosen for the task at hand. I set the requirements and the data model, make the key decisions, and verify the result with tests that I first check can fail. Each repository's README states where AI assistance was used.

## Contact

[LinkedIn](https://www.linkedin.com/in/dimitrije-jovic-7b7a8a410/)
