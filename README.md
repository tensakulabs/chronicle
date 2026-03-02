# Chronicle

MCP server for persistent, searchable code indexing. Gives AI assistants instant access to your codebase — 50x less context than grep.

## Overview

Chronicle builds a persistent index of your codebase using Tree-sitter, enabling AI assistants to find code precisely without burning context on full-file searches.

## Features

- Pre-built code indexing with accurate identifier extraction
- Fast queries returning precise results
- SQLite database storage for portability and persistence
- Signature extraction for class/method definitions
- Time-based filtering to track recent changes
- Session notes that persist between conversations
- Built-in task management

## Supported Languages

TypeScript, JavaScript, Python, Rust, Go, C#, Java, C/C++, PHP, Ruby

## Installation

```bash
npm install -g @tensakulabs/chronicle
```

## License

MIT © 2026 Tensaku Labs
