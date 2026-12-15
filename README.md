# Image Edit

Edit images inside the session workspace without leaving the chat. The tool
runs fully offline on Pillow (already a core dependency), refuses suspicious
inputs, and returns the edited image as an attachment instead of a bare path.

## Install

QwenPaw 2.3.0+ (plugin SDK 1.2). Pick whichever fits:

- **AgentScope Plugin Marketplace** — open QwenPaw → Settings → Plugin
  Manager → Marketplace, search for "Image Edit", install.
- **From this repository** — grab the
  [v1.0.0 release archive](https://github.com/rezian33/qwenpaw-plugin-image-edit/releases/download/v1.0.0/image-edit-1.0.0.zip)
  (the zip holds a single `image-edit/` folder), then Plugin Manager →
  Install → local ZIP, or paste the archive URL.
- **Manual** — copy this folder to `plugins/tool/image-edit/` in a QwenPaw
  source checkout.

No configuration or API key is needed; Pillow is already a QwenPaw core
dependency.

## Tools

### `edit_image`

| Parameter | Type | Notes |
| --- | --- | --- |
| `operation` | enum | `info`, `resize`, `crop`, `rotate`, `convert`, `compress` |
| `path` | string | Workspace-relative image path (`.png`, `.jpg`, `.jpeg`, `.webp`, `.bmp`, `.gif`, `.tif`, `.tiff`) |
| `width` / `height` | integer | Target size for `resize` (1-20000) |
| `fit` | enum | `exact` (stretch), `contain` (largest image that fits inside the box), `cover` (fill the box, centre crop) |
| `box` | integer[4] | `[left, top, right, bottom]` for `crop` |
| `degrees` / `mirror` | number / boolean | Clockwise rotation for `rotate`; multiples of 90 are transposed without resampling (the result is still re-encoded in the target format) |
| `format` | enum | Target format for `convert`; defaults to the source format |
| `quality` | integer | Starting lossy quality (1-100) for JPEG/WEBP; `compress` lowers it automatically |
| `max_bytes` | integer | Byte budget for `compress` (JPEG by default, WEBP supported) |
| `auto_orient` | boolean | Apply EXIF orientation first (default `true`) |
| `output_name` | string | Name of the stored result; the suffix is replaced with the real format's |

Every non-`info` operation returns the edited image as an `image` content
block plus metadata (`width`, `height`, `mode`, `format`, `bytes`, `output`).
`info` returns only text, because inspecting a file should not create media.

## Safety

- Inputs are resolved through the session workspace service: symlinks are
  followed only when their target stays inside the workspace, and whatever
  the link resolves to must be a regular file, so devices and pipes are
  refused before reading.
- Files above 50 MB and images above 40 MP or 20,000 px per side are rejected
  **before** the pixels are decoded, so a decompression bomb cannot allocate
  hundreds of megabytes first.
- The decoded format must match the file suffix, so a renamed file cannot pick
  an unexpected decoder.
- Resize targets and expanded rotations are measured against the same pixel
  budget before Pillow allocates them.
- Transparency is flattened onto white before JPEG encoding, and CMYK/16-bit
  modes are converted per target format so saving cannot fail half way.
- `compress` reports an error when the byte budget is unreachable instead of
  silently returning an oversized file.
- Decoding, transformations and encoding run through the plugin resource
  scope, off the event loop, so the agent stays responsive on large photos.
- Results are written through the plugin media store with unique default
  names, and served from the plugin's URL prefix.

## Example prompts

- "Resize `assets/logo.png` to 256 px wide."
- "Crop `screenshots/app.png` to the top-left 1280x720 area."
- "Compress `photos/scan.jpg` so it is under 200 KB."
- "Convert `diagram.webp` to PNG."
- "What size is `photos/holiday.jpg`?"

## Development

The tool body is a pure-Pillow module with a thin QwenPaw plugin shell, so it
can be exercised against a development install of QwenPaw:

```bash
python -m pip install qwenpaw pytest pillow
python -m pytest tests -q
python -m qwenpaw.plugins.check . --runtime
```

`tests/test_image_edit.py` covers every operation, the size/format/mode
guards, workspace confinement, byte-budget search and the SDK manifest.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
