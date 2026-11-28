# awesome-m5stack-capsule

EspHub projects and firmware examples for **M5Stack Capsule** (`m5stack/capsule`).

## Supported Boards

| Board ID | Model | SoC | Flash | `m5_board_id` |
|---|---|---|---|---|
| `m5stack/capsule` | M5Stack Capsule | `esp32s3` | 8 MB (Quad) | `139` |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `buttons` | Capsule Buttons | `m5stack/capsule` | `1ae6223f-7fa2-4252-acfd-d2893744b079` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```
