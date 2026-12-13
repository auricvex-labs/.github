<div align="center">

<img src="https://github.com/auricvex-labs.png" width="96" height="96" alt="Auricvex Labs logo" />

# Auricvex Labs

Independent software lab building tools for people who run their own systems.

Think like an architect. Build like a programmer.

[auricvex.tech](https://auricvex.tech)

</div>

## What we're building

- **Auric** — a personal agent scoped to one developer's software lifecycle: durable runs, structured tools, content-bound approvals, and its own persistent computer. In development.
- **[Chamberlain](https://chamberlain.auricvex.tech)** — a secret manager and KMS: store secrets once, push them to the platforms that need them, and serve them at runtime through a scoped pull API. Live.
- **Auricvex Account** — a central identity service with first-party session sharing across Auricvex apps, plus an Android broker app. In development.
- **Peekbase** — an Android database browser with a Rust core: browse Postgres from your phone, follow foreign keys, export safely. In development.
- **Family Hub and VexLock** — a family account and encrypted family vault. In design.

Most product repositories are private while they are in development and are
migrating to this organization gradually.

## Open source

Templates live in this organization. Developer tools are still under
[@auricvex](https://github.com/auricvex) while they migrate:

- [spectro](https://github.com/auricvex-labs/spectro),
  [spectro-js](https://github.com/auricvex-labs/spectro-js),
  [spectro-kotlin](https://github.com/auricvex-labs/spectro-kotlin) — modular
  observability helpers over OTLP for Rust, TypeScript, and Kotlin/Android.
- Templates for
  [Rust hexagonal services](https://github.com/auricvex-labs/rust-hexagonal-template),
  [Rust libraries](https://github.com/auricvex-labs/rust-library-template),
  [SvelteKit](https://github.com/auricvex-labs/sveltekit-template),
  [TypeScript libraries](https://github.com/auricvex-labs/typescript-library-template),
  [Jetpack Compose](https://github.com/auricvex-labs/android-jetpack-compose-template),
  [Android libraries](https://github.com/auricvex-labs/android-library-template),
  and [Android + Rust UniFFI](https://github.com/auricvex-labs/android-uniffi-template).

## How we build

- Boundaries, interfaces, data flow, and failure modes first; surface second.
- KISS and YAGNI: build what is needed now, leave clean seams for what comes next.
- Documentation and tests are part of done, not a follow-up.
- Rust, SvelteKit with Bun, and Kotlin with Jetpack Compose.
- Self-hosted where control matters: our own runners, our own vault, our own identity.

## Contact

[auricvex.tech](https://auricvex.tech) · auricvex@gmail.com · Indonesia
