# bidama-shuusei

shuusei (修正): amendment — declared data amended without being edited: put a value at a dotted path, delete it, merge into it, upsert a list element by key, and amend a keyed set of objects (Kubernetes by `object_key`) by judged patch entries that are refused alone when the op is bad, the target is absent or a path was already taken

shuusei (修正): a blue bidama: amendment — declared data amended without being edited

## Use

In a project's Bluefile:

```
source("bidama-shuusei", "github:pleme-io/bidama-shuusei", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("shuusei", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/shuusei/shuusei.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/shuusei` with its history.
