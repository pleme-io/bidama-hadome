# bidama-hadome

hadome (歯止め): ratchet pawl — a baseline ratchet: recorded debt may shrink or hold, never grow; parse the `<kind>: <key> <size>` baseline, judge a measurement (unrecorded / held / grew), name every failure as a kyohi refusal, list orphans and shrunk rows, render a sorted baseline

hadome (歯止め): a blue bidama: ratchet pawl — a baseline ratchet

## Use

In a project's Bluefile:

```
source("bidama-hadome", "github:pleme-io/bidama-hadome", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("hadome", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/hadome/hadome.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/hadome` with its history.
