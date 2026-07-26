# Contributing to Sign2Voice

## Build from Source

1. Clone the repository
2. Open in VSCode with [EIDE](https://github.com/github0null/eide) extension
3. Select target `finaltest` (AC5 toolchain, Cortex-M7)
4. Build → Flash with ST-Link V2

## Code Style

- C99 for application code
- 4-space indentation
- Function names: `snake_case` (`config_get_volume`)
- Type names: `PascalCase` (`SystemConfig`, `ErrorCode`)
- All Service modules expose `init/start/stop/deinit` lifecycle where applicable
- Return `ErrorCode` instead of raw `int`

## Pull Request Checklist

- [ ] Compiles with AC5 (0 errors, 0 warnings)
- [ ] Tested on STM32H743VIT6 hardware
- [ ] No new global variables without justification
- [ ] Docs updated if API changes
