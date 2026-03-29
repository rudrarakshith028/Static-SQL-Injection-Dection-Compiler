# PHP SQL Injection Static Analysis Tool

## Overview

A web-based static analysis tool for detecting SQL injection vulnerabilities in PHP code. The entire 12-stage analysis pipeline (Weeks 3–14) from the C++ header files has been ported to TypeScript and runs entirely client-side in the browser.

## Features

- **Full Pipeline**: 12-stage analysis (Lexer → Parser → Symbol Table → Semantic → Taint Sources → CFG → Taint Propagation → Inter-Procedural → SQL Patterns → Vuln Classifier → Compiler Pass → Test Suite)
- **Real-time Analysis**: Runs in the browser — no server round-trip needed
- **Vulnerability Classification**: HIGH / MEDIUM / LOW severity with remediation guidance
- **Taint Tracking**: Forward dataflow analysis using worklist algorithm
- **Test Suite**: 8 built-in test cases with accuracy, precision, recall, F1 metrics
- **Compiler Diagnostics**: GCC/Clang-style output
- **Final Report**: Comprehensive summary of all findings

## Architecture

### Frontend
- `client/src/pages/home.tsx` — Main UI: code editor + tabbed results (Vulnerabilities, Pipeline, Tests, Report)
- `client/src/lib/php-analyzer.ts` — Complete TypeScript port of the C++ pipeline

### Backend
- Minimal Express backend (no analysis logic server-side; analysis is purely client-side)

## Pipeline Stages

| Week | Stage | Description |
|------|-------|-------------|
| 03 | Lexer | PHP tokenizer |
| 03 | Parser | Recursive-descent AST builder |
| 04 | Symbol Table | Variable/function registration |
| 05 | Semantic Analysis | Type & declaration checks |
| 06 | Taint Sources | Identifies `$_GET`, `$_POST`, etc. |
| 07 | CFG | Control flow graph construction |
| 08 | Taint Propagation | Forward dataflow (worklist) |
| 09 | Inter-Procedural | Cross-function taint analysis |
| 10 | SQL Patterns | Detects SQL query construction |
| 11 | Vuln Classifier | HIGH/MEDIUM/LOW severity |
| 12 | Compiler Pass | Compiler-style diagnostics |
| 13 | Test Suite | 8 automated test cases with metrics |

## Design Tokens

Dark-capable color scheme with cyan primary (`188 80%`), purple accent (`262 65%`), and dark sidebar (`222 25%`). Light mode also fully supported.

## Running

```bash
npm run dev
```

Runs on port 5000.
