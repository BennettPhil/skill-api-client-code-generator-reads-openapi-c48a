---
name: api-client-code-generator-reads-openapi-c48a
description: An API client code generator that reads an OpenAPI specification and produces a typed HTTP client library....
version: 0.1.0
license: Apache-2.0
---

# api-client-code-generator-reads-openapi-c48a

## Purpose

Use this skill to implement and operate: An API client code generator that reads an OpenAPI specification and produces a typed HTTP client library. Generate functions for each endpoint with proper error handling and request/response types..

## Instructions

1. Run `./scripts/run.sh --help` to inspect supported inputs.
2. Run `./scripts/run.sh "<target>"` to generate an execution plan and recommended checks.
3. Review the emitted checklist and adapt it for your repository or environment.

## Inputs

- A target name or path as the main argument.
- Optional `--context` text to provide extra constraints.

## Outputs

- A structured checklist printed to stdout.
- Exit code `0` on success and non-zero on invalid usage.

## Constraints

- This starter implementation is intentionally minimal.
- Tailor the generated checklist before using it in production workflows.
