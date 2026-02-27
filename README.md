# LookAround

This repository captures a practical fix for a repeated issue: AI-generated implementations for niche MapKit Look Around use cases were producing broken or incomplete interactive experiences, even in clean projects and even when pointed at official docs.

Instead of relying on generated code alone, this repo keeps official Apple sample code in-repo so coding agents can reference working implementations directly.

## Problem

- Repeated attempts to generate a simple interactive map with Look Around resulted in non-working code.
- Documentation-only prompting was not enough for reliable output in this Mac app niche.
- The generated code often made assumptions and omitted critical implementation detail.

## Solution

- Find the correct official Apple sample by topic.
- Resolve the direct sample ZIP from Apple DocC JSON metadata.
- Download and unpack into `.apple_code_samples/<sample-slug>/`.
- Keep the sample in the repo so agents can learn from concrete working code, not just abstract docs.

## Included

- Apple sample snapshot:
  - `.apple_code_samples/explore_a_location_with_a_highly_detailed_map_and_look_around/`
- Reusable Codex skill:
  - `skills/apple-samplecode-fetch/SKILL.md`
  - `skills/apple-samplecode-fetch/agents/openai.yaml`
