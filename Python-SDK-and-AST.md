# Python SDK & Canonical AST

## `RTFSClient` v1 Contract

`RTFSClient` and `ScriptDocument` (`docs/schema.v1.json`) follow semantic versioning guarantees:

```python
import asyncio
from rtfs import RTFSClient


async def main() -> None:
    async with RTFSClient() as client:
        doc = await client.get_document("Arrival")
        print(doc.metadata.title, len(doc.scenes))

        # Stream large corpora as each item completes
        async for item in client.iter_batch_export("queries.txt", "./corpus", fmt="fountain"):
            print(item.query, item.ok, item.detail)


asyncio.run(main())
```

## Cache Backends & Plugins

- **Cache URIs** (`RTFS_CACHE_URL`): `disk://~/.cache/rtfs`, `redis://`, `rediss://`, `memory://`, `none://`.
- **Custom Providers**: Publish an entry point under `[project.entry-points."rtfs.providers"]` subclassing `BaseProvider`. Plugins are automatically discovered by `ScriptAggregator` and `MCPService`.
