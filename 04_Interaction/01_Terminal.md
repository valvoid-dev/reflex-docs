# Terminal Interaction

## Runner ID Commands

Runner IDs are custom entries in your configuration that let you organize 
and run a specific group of tests. One such group is `units`, from the
[Basic Config Example](/03_Config/02_Examples/01_Basic.md). In addition, you 
can append a [runtime config](/03_Config/01_Schema/01_Layers.md#runtime-arguments-layer) 
to temporarily override the persisted configuration. For example, you could 
disable `code` coverage by setting it to `null` as follows:

```bash
./reflex units units.code=null
```

## Standalone Flag Options

Reflex also supports standalone flag options, which can be run as individual 
commands. For example, to check the installed version:

```bash
./reflex --version
```

- `-h` | `--help`: Display help information.
- `-v` | `--version`: Show the currently installed Reflex version.