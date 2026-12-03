# Minor Release Changes

## Executable Path Indicator

Version 1.1.0 exposes its CLI entry point through the `executable` path indicator:

```json
{
    "structure": {
        "/reflex": "executable"
    }
}
```

The generated wrapper can be executed directly from the project root without manually creating a custom wrapper:

```bash
./reflex <tests>
```