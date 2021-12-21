Aranym supports up to 32 Atari "drives" that are simply mounted from host directories.

| Name | Type | Default | Meaning |
|------|------|---------|---------|
| Symlinks | string | "posix" | One of - "conv", "posix" |
| A-Z0-5 | path | (none) | Host path to the directory being mounted with a trailing ":" if filenames are "half sensitive" |

Note Aranym's term "half sensitive" seems to be what other filesystems call "case insensitive".