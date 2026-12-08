# kv

The map operations Go's standard library leaves out, for typed `map[K]V`: pick, omit, invert, merge, filter, sorted keys and sorted iteration.

[![tests](https://github.com/bold-minds/kv/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/kv/actions/workflows/test.yaml)
[![coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/529eb6b950984a830952a26813b4ff5e/raw/coverage.json)](https://github.com/bold-minds/kv/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/kv.svg)](https://pkg.go.dev/github.com/bold-minds/kv)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Why

The stdlib `maps` package gives you `Clone`, `Copy`, `DeleteFunc`, `Equal`, and iterator-returning `Keys`/`Values`. It has no keep-these-keys, drop-these-keys, invert, merge, or sorted traversal. `kv` adds them as plain generic functions on typed maps. Every function returns a new map or slice and leaves its input alone, except the explicit `*InPlace` variants. It uses only the standard library (`cmp`, `iter`, `maps`, `reflect`, `slices`); `reflect` is used only by `OmitValues`.

## Install

```bash
go get github.com/bold-minds/kv
```

Requires Go 1.23 or later (for `iter.Seq2`).

## Quick start

```go
package main

import (
	"fmt"

	"github.com/bold-minds/kv"
)

func main() {
	user := map[string]any{
		"id":       42,
		"email":    "alice@example.com",
		"password": "redacted",
		"role":     "admin",
	}

	// Strip sensitive fields before logging
	fmt.Println(kv.Omit(user, "password"))

	// Keep only the fields a public API response may show
	fmt.Println(kv.Pick(user, "id", "email"))

	// Merge config layers; later maps override earlier ones
	defaults := map[string]int{"retries": 3, "timeout": 30, "workers": 1}
	overrides := map[string]int{"timeout": 60}
	fmt.Println(kv.Merge(defaults, overrides))

	// Swap keys and values: map[int]string becomes map[string]int
	byID := map[int]string{1: "alice", 2: "bob"}
	fmt.Println(kv.Invert(byID)["bob"])

	// Keys in numeric order, not string order
	scores := map[int]string{100: "a", 1: "b", 20: "c", 2: "d", 10: "e"}
	fmt.Println(kv.SortedKeys(scores))

	// Range over entries in key order
	var pairs []string
	for k, v := range kv.SortedEntries(scores) {
		pairs = append(pairs, fmt.Sprint(k, "=", v))
	}
	fmt.Println(pairs)
}
```

Output:

```
map[email:alice@example.com id:42 role:admin]
map[email:alice@example.com id:42]
map[retries:3 timeout:60 workers:1]
2
[1 2 10 20 100]
[1=b 2=d 10=e 20=c 100=a]
```

## API

All functions accept a nil map and treat it as empty.

### New maps

| Function | What it does |
|---|---|
| `Pick[K comparable, V any](m map[K]V, keys ...K) map[K]V` | Entries whose key is in `keys`. Missing keys are skipped. |
| `Omit[K comparable, V any](m map[K]V, keys ...K) map[K]V` | Entries whose key is not in `keys`. |
| `OmitValues[K comparable, V any](m map[K]V, values ...V) map[K]V` | Entries whose value is not `reflect.DeepEqual` to any of `values`, so `V` may hold slices or maps. O(len(m) × len(values)). NaN values cannot be matched; use `Filter`. |
| `Invert[K, V comparable](m map[K]V) map[V]K` | Keys and values swapped. If several keys share a value, one of them wins, unspecified which. |
| `Merge[K comparable, V any](maps ...map[K]V) map[K]V` | Union of all maps; for a key in several maps, the last one wins. Shallow. |
| `Filter[K comparable, V any](m map[K]V, pred func(K, V) bool) map[K]V` | Entries for which `pred` returns true. |
| `Values[K comparable, V any](m map[K]V, keys ...K) map[K]V` | Same as `Pick`, under a name that reads better for lookups. Compare `len` of the result with `len(keys)` to see whether any were missing. |

### In place

Each deletes from `m` and returns `m`.

| Function | What it does |
|---|---|
| `PickInPlace[K comparable, V any](m map[K]V, keys ...K) map[K]V` | Deletes every key not in `keys`. |
| `OmitInPlace[K comparable, V any](m map[K]V, keys ...K) map[K]V` | Deletes the listed keys. |
| `FilterInPlace[K comparable, V any](m map[K]V, pred func(K, V) bool) map[K]V` | Deletes entries for which `pred` returns false: the opposite polarity of `maps.DeleteFunc`. |

### Keys and values

| Function | What it does |
|---|---|
| `Keys[K comparable, V any](m map[K]V) []K` | Every key, unspecified order. |
| `FilteredKeys[K comparable, V any](m map[K]V, pred func(K, V) bool) []K` | Keys for which `pred` returns true, unspecified order. |
| `SortedKeys[K cmp.Ordered, V any](m map[K]V) []K` | Keys in ascending order, compared with `cmp.Compare`. |
| `SortedKeysDesc[K cmp.Ordered, V any](m map[K]V) []K` | Keys in descending order. |
| `SortedKeysFunc[K comparable, V any](m map[K]V, cmpFn func(a, b K) int) []K` | Keys sorted by `cmpFn`, for key types that are not `cmp.Ordered`. `cmpFn` must not be nil. |
| `ValueOr[K comparable, V any](m map[K]V, key K, def V) V` | `m[key]`, or `def` if `key` is absent. |

### Ordered iteration

Go randomizes the order of `for range` over a map, so a "sorted map" cannot exist. These functions return an `iter.Seq2` instead, which yields the entries in key order:

```go
for k, v := range kv.SortedEntries(m) {
	fmt.Println(k, "=", v)
}
```

| Function | What it does |
|---|---|
| `SortedEntries[K cmp.Ordered, V any](m map[K]V) iter.Seq2[K, V]` | Entries in ascending key order. |
| `SortedEntriesDesc[K cmp.Ordered, V any](m map[K]V) iter.Seq2[K, V]` | Entries in descending key order. |
| `SortedEntriesFunc[K comparable, V any](m map[K]V, cmpFn func(a, b K) int) iter.Seq2[K, V]` | Entries in the order `cmpFn` defines. `cmpFn` must not be nil. |

The keys are sorted once when iteration starts; breaking out of the loop early stops the iteration there.

### How sorting works

`cmp.Ordered` covers strings, every integer width and both float types, so a `map[int]T` sorts as `1, 2, 10, 20, 100`. `cmp.Compare` puts NaN before every other value, so `SortedKeys` and `SortedEntries` yield NaN keys first and the `Desc` variants yield them last. For `bool`, struct, pointer or array keys, use the `Func` variants with your own comparator.

## kv, dig, or stdlib `maps`

| Use case | Reach for |
|---|---|
| Walk the `map[string]any` / `[]any` trees from `json.Unmarshal` | [`bold-minds/dig`](https://github.com/bold-minds/dig) |
| Pick, omit, invert, merge, filter or sort a typed `map[K]V` | `kv` |
| `Clone`, `Copy`, `DeleteFunc`, `Equal`, iterator `Keys`/`Values` | stdlib `maps` |

## Non-goals

- **No nested maps.** `kv` works on the top level of one map. Use [`bold-minds/dig`](https://github.com/bold-minds/dig) for nested data.
- **No `Must*` variants.** Missing keys give an empty result or the default you pass.
- **No reflection beyond `OmitValues`**, which uses `reflect.DeepEqual` so `V` may be non-comparable.

## Related bold-minds packages

- [`bold-minds/dig`](https://github.com/bold-minds/dig): navigation through `map[string]any` / `map[any]any` / `[]any`.
- [`bold-minds/each`](https://github.com/bold-minds/each): slice operations such as find, filter and group.
- [`bold-minds/list`](https://github.com/bold-minds/list): set operations on slices; useful on the result of `Keys`.
- [`bold-minds/to`](https://github.com/bold-minds/to): safe type conversion for extracted values.

## License

MIT, see [LICENSE](LICENSE).
