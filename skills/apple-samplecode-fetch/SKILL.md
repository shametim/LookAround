---
name: apple-samplecode-fetch
description: Find and download Apple Developer sample code projects for a user topic (for example Look Around, MapKit, ARKit, SwiftUI). Use when a user asks which Apple sample matches a feature and wants the example code downloaded and unpacked locally. Resolve matches from the Apple Sample Code index, extract the direct ZIP URL from DocC JSON, and unpack into <cwd>/.apple_code_samples/<sample-slug>/.
---

# Apple Samplecode Fetch

Follow this end-to-end workflow.

## Why This Exists

- AI-generated code for niche Apple platform features can miss critical details and ship broken behavior.
- For Look Around and similar MapKit features, Apple sample projects are often the most reliable implementation source.
- This workflow prioritizes official sample code retrieval and local unpacking so agents can reference working code directly.

## Inputs

- Required: user topic or feature phrase.
- Optional: preferred workspace path (default to current `cwd`).

## Workflow

1. Capture keywords from the request.
2. Read Apple Sample Code markdown index:
```bash
curl -sL 'https://docs.developer.apple.com/tutorials/data/documentation/samplecode.md'
```
3. Find candidate entries by keyword:
```bash
curl -sL 'https://docs.developer.apple.com/tutorials/data/documentation/samplecode.md' \
| rg -in 'look around|look_around|mapkit|<keyword>'
```
4. Extract the matching `doc://...` identifier and convert it to the DocC JSON path:
```text
doc://com.apple.documentation/documentation/mapkit/mapkit_for_appkit_and_uikit/explore_a_location_with_a_highly_detailed_map_and_look_around
-> https://developer.apple.com/tutorials/data/documentation/mapkit/mapkit_for_appkit_and_uikit/explore_a_location_with_a_highly_detailed_map_and_look_around.json
```
5. Fetch metadata and read the direct ZIP URL:
```bash
curl -sL '<docc-json-url>' | jq -r '.metadata.title, .sampleCodeDownload.action.identifier'
```
6. Build the destination folder under the active workspace:
```bash
ROOT='<cwd>/.apple_code_samples'
SLUG='<sample-slug>'
DEST="$ROOT/$SLUG"
mkdir -p "$DEST"
```
7. Download and unpack directly into that folder:
```bash
curl -fL '<zip-url>' -o "$DEST/<sample-name>.zip"
unzip -o "$DEST/<sample-name>.zip" -d "$DEST"
```
8. Verify extraction:
```bash
ls -la "$DEST"
```
9. Return the selected sample title, documentation URL, ZIP URL, and local extracted path.

## Selection Rules

- Prefer exact keyword matches in the sample title or doc identifier.
- If multiple strong matches exist, present the top two and ask which to download.
- If one match is clearly dominant, proceed without asking.

## Output Contract

- Always store results in `<cwd>/.apple_code_samples/<sample-slug>/`.
- Keep both the ZIP and extracted project files in the sample folder.
- Provide absolute local paths in the final response.

## Notes

- `https://developer.apple.com/documentation/samplecode` is JS-rendered. Prefer its markdown and JSON data endpoints for automation.
- The markdown index is the source of `doc://` identifiers; DocC JSON contains the `sampleCodeDownload` URL.
