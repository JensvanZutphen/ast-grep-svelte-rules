# Svelte Rules for AST-Grep

A collection of AST-Grep rules for linting and analyzing Svelte code, with a focus on Svelte 5 best practices and migration patterns.

## Overview

This repository contains custom AST-Grep rules specifically designed for Svelte applications. These rules help developers:
- Identify legacy patterns that should be updated for Svelte 5
- Enforce best practices and coding standards
- Facilitate large-scale refactoring efforts
- Maintain code quality across Svelte projects

## Getting Started

### Prerequisites

- [AST-Grep](https://ast-grep.github.io/) installed
- Node.js and npm for building the Svelte parser

### Parser Setup

The rules in this repository require a custom Svelte parser. To set it up:

```bash
# Clone the Svelte tree-sitter grammar
git clone https://github.com/tree-sitter-grammars/tree-sitter-svelte
cd tree-sitter-svelte

# Install dependencies
npm install

# Build the parser (adjust extension based on your OS)
# Linux:
npx tree-sitter build --output ../parsers/svelte.so
# macOS:
# npx tree-sitter build --output ../parsers/svelte.dylib
# Windows:
# npx tree-sitter build --output ../parsers/svelte.dll
```

## Available Rules

### Svelte 5 Migration Rules

These rules help identify patterns that should be updated for Svelte 5:

- `avoid-export-let`: Recommends using `$props()` instead of `export let` for typed props
- `avoid-store-auto-sub`: Identifies automatic store subscriptions that should use runes
- `avoid-create-event-dispatcher`: Suggests alternatives to `createEventDispatcher`
- `avoid-reactive-label`: Recommends `$state()` over reactive labels (`$:`)
- `avoid-on-directives`: Points out traditional event directives that should use runes

### Svelte Legacy Patterns

- `svelte-legacy-component`: Identifies legacy component usage patterns
- `svelte-legacy-lifecycle`: Points out deprecated lifecycle methods
- `svelte-legacy-slots`: Highlights legacy slot usage

### Svelte Control Flow

- `svelte-if-block`: Identifies Svelte `{#if}` blocks
- `svelte-else-if`: Identifies Svelte `{:else if}` blocks
- `svelte-else`: Identifies Svelte `{:else}` blocks
- `svelte-each`: Identifies Svelte `{#each}` blocks
- `svelte-each-with-index`: Identifies `{#each}` blocks with index variables
- `svelte-each-keyed`: Identifies keyed `{#each}` blocks
- `svelte-await-then`: Identifies `{#await}` blocks with `{:then}` handlers
- `svelte-await-catch`: Identifies `{#await}` blocks with `{:catch}` handlers

## Usage

### Running Rules

To run these rules against your Svelte codebase:

```bash
# Run all configured rules
ast-grep scan

# Run a single rule
ast-grep scan --rule rules/avoid-export-let.yml

# Run rules on specific directory
ast-grep scan --lang svelte src/
```

### Using with Custom Parser

Make sure to specify the custom parser when running the rules:

```bash
ast-grep scan --rule rules/avoid-export-let.yml --parser ./parsers/svelte.so src/
```

## Integration Examples

### Svelte 5 Migration Workflow

```bash
# Scan for all legacy patterns
ast-grep scan

# Focus on specific legacy patterns
ast-grep scan --rule rules/avoid-reactive-label.yml src          # Find $: reactive labels
ast-grep scan --rule rules/avoid-export-let.yml src              # Find export let statements
ast-grep scan --rule rules/avoid-on-directives.yml src           # Find on: directives
ast-grep scan --rule rules/avoid-create-event-dispatcher.yml src # Find createEventDispatcher usage
ast-grep scan --rule rules/avoid-store-auto-sub.yml src          # Find $store auto-subscriptions
```

## Contributing

Contributions are welcome! Feel free to:

1. Add new rules for Svelte best practices
2. Improve existing rules
3. Add documentation and examples
4. Report issues or suggest improvements

### Creating New Rules

1. Create a new `.yml` file in the `rules/` directory
2. Follow the AST-Grep rule format:
   ```yaml
   id: rule-identifier
   message: "Description of the issue"
   severity: warning|error|info|hint
   language: svelte
   rule:
     # Rule pattern here
   ```
3. Test your rule with `ast-grep scan --rule rules/your-rule.yml`

## Related Projects

- [AST-Grep](https://ast-grep.github.io/): The structural search tool these rules are built for
- [Tree-sitter Svelte](https://github.com/tree-sitter-grammars/tree-sitter-svelte): The Svelte parser used by these rules
- [Svelte 5 Documentation](https://svelte-5-preview.vercel.app/docs/introduction): Official Svelte 5 documentation with runes and other new features