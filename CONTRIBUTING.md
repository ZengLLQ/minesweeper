# Contributing to Minesweeper (Rust + egui)

Thank you for your interest in contributing to **Minesweeper (Rust + egui)**!

## Tech Stack

- Pure Rust (2021 edition) with `eframe`/`egui` 0.31 and `rodio` 0.20 procedural audio

## Getting Started

1. Fork the repository and create a topic branch from the default branch:
   ```bash
   git checkout -b feat/your-feature
   ```
2. Set up your local development environment:
   ```bash
   cargo run
   ```
3. Run verification before opening a pull request:
   ```bash
   cargo test && cargo clippy
   ```

## Guidelines

- Keep icons procedurally drawn with `egui::Painter` and sound effects synthesized in-memory without adding heavy binary assets.
- Keep pull requests focused on a single logical change.
- Follow existing formatting and lint conventions in the repository.
- Add or update tests whenever you fix a bug or introduce new behavior.
