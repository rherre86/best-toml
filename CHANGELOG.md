# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org/).

## [0.0.2] - 2026-11-28
### Fixed
- Values on `key = value` lines (strings, numbers, booleans, dates) and trailing comments are now highlighted
- Date-times are no longer split into numbers; local dates and local times are recognized
- Nested arrays such as `[1, 2]` are no longer highlighted as table headers
- Literal strings ending in a backslash (`'C:\Users\'`) are highlighted
- Signed numbers (`-5`, `+inf`) are highlighted completely

### Added
- Multi-line strings (`"""…"""`, `'''…'''`)
- Quoted and dotted keys (`"__init__.py" = …`, `site."google.com" = …`)
- `inf` and `nan`
- Grammar snapshot test (`npm test`)

### Removed
- Placeholder screenshot and unused `MARKETPLACE_DESCRIPTION.md` from the package
- Parentheses from bracket configuration (TOML has none)

## [0.0.1] - 2025-11-29
### Added
- Initial release of Best TOML with:
  - TOML language registration
  - Syntax highlighting for keys, values, tables, strings, numbers, booleans and datetimes
  - Basic language configuration (comments, brackets, auto-closing pairs)
