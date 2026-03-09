# cut -- negative field indices

A patch for GNU `cut` (coreutils) that adds negative field index support to `-f`.

## What it does

Extends `cut -f` so that negative values select fields from the **end** of the line:

| Spec | Meaning |
|------|---------|
| `-1` | Last field |
| `-2` | Second to last |
| `2,-1` | Field 2 and last field (mixed) |

## Example

```sh
pwd | cut -d '/' -f -1   # last path component (current directory name)
echo "a:b:c:d:e" | cut -d ':' -f -2   # → d
echo "a:b:c:d:e" | cut -d ':' -f 2,-1 # → b:e
```

## Applying the patch

Tested against coreutils commit `0422f0fd4b5414098e10c4518a68d0d21f584119` (`master`, March 2026).

```sh
git clone git@github.com:coreutils/coreutils.git
cd coreutils
git checkout 0422f0fd4b5414098e10c4518a68d0d21f584119
./bootstrap
./configure
git apply /path/to/cut-negative-fields.patch
make src/cut
```

## Notes

- Only affects `-f` (field mode). Byte (`-b`) and character (`-c`) modes are unchanged.
- Mixed positive and negative specs are supported in a single list.
- Negative indices that exceed the field count are silently ignored.
- Branch `cut--` in the working coreutils clone tracks the change.
