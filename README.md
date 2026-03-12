# GENSHIAI STT SDK

Public distribution repository for the GENSHIAI STT SDK.

This repository is not the source code repository. It exists to provide:

- release assets
- installation and quickstart guidance
- changelog and release notes
- public support entry points

The SDK implementation is maintained in a private source repository.

## Packages

| Package | Registry | Install |
| --- | --- | --- |
| `genshiai-stt` | PyPI | `pip install genshiai-stt` |
| `genshiai-stt[native]` | PyPI | `pip install genshiai-stt[native]` |
| `@genshiai/stt` | npm | `npm install @genshiai/stt` |
| `@genshiai/stt-web` | npm | `npm install @genshiai/stt-web` |

Native platform packages are installed automatically where applicable.

## Quickstart

### Python

```python
import asyncio

from genshi_stt import GenshiSTTClient


async def main() -> None:
    async with GenshiSTTClient(api_key="gw-...") as client:
        with open("recording.wav", "rb") as f:
            result = await client.transcribe(f.read())
        print(result.text)


asyncio.run(main())
```

### Node.js / TypeScript

```ts
import { GenshiSTTClient } from '@genshiai/stt';

const client = new GenshiSTTClient({ apiKey: 'gw-...' });
const result = await client.transcribe(audioBuffer);
console.log(result.text);
```

### Browser

```ts
import { GenshiSTTClient } from '@genshiai/stt-web';

const client = new GenshiSTTClient({ apiKey: 'gw-...' });
await client.init();
const result = await client.transcribe(audioBuffer);
console.log(result.text);
```

## Release Assets

GitHub Releases on this repository contain:

- CLI binaries for macOS ARM64, Linux x64, and Windows x64
- Node native addons for macOS ARM64, Linux x64, and Windows x64
- Python wheel and source distribution
- Python native wheels for macOS ARM64, Linux x64, and Windows x64

Latest release:

- `v1.0.1`: https://github.com/genshiai/genshiai-stt-sdk/releases/tag/v1.0.1

## Changelog

- CHANGELOG: [CHANGELOG.md](./CHANGELOG.md)
- Releases: https://github.com/genshiai/genshiai-stt-sdk/releases

## Support

- Issues: https://github.com/genshiai/genshiai-stt-sdk/issues
- Email: sdk@genshi.ai

## License

Proprietary. Copyright (c) 2026 GENSHI Works Inc. All rights reserved.
