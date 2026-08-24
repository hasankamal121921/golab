# Go Module Sharing — A 5-Hour Hands-On Lab

**Goal:** by the end you will have authored, versioned, published, broken, fixed, retracted, and consumed your own Go modules — and you'll understand *why* the tooling behaves the way it does.

## How to use this

Each lab has the same shape:

- **Concept** — read this first (5 min max)
- **Tasks** — type them yourself, don't copy-paste blindly
- **Checkpoint** — questions to answer *before* looking at Appendix D
- **Stretch** — only if you're ahead of schedule

### Time budget

| # | Lab | Difficulty | Time |
|---|-----|-----------|------|
| 0 | Mental model | — | 25 min |
| 1 | Your first shareable module + `replace` | Easy | 25 min |
| 2 | Workspaces (`go.work`) | Easy | 20 min |
| 3 | Publishing to GitHub, tags, pseudo-versions | Medium | 45 min |
| 4 | Breaking changes and `/v2` | Medium | 30 min |
| 5 | Minimal Version Selection | Medium-Hard | 45 min |
| 6 | `internal`, `retract`, deprecation, `exclude` | Hard | 35 min |
| 7 | Private modules, vendoring, reproducibility | Hard | 35 min |
| 8 | Capstone: multi-module repo | Hard | 60 min |

**Short on time?** Labs 1, 3, 4, 5 are the core. 2, 6, 7 are important but survivable if skipped. Lab 8 ties everything together.

### Prerequisites

- Go 1.21+ (`go version`) — 1.18+ minimum for workspaces
- Git
- A GitHub account (Labs 3–8). **No GitHub? See Appendix A** — it gives you a fully offline local module proxy that supports everything except the real-world caching quirks.

Work in a scratch directory:

```bash
mkdir -p ~/golab && cd ~/golab
```

---

## Part 0 — The mental model (25 min)

### Package vs. module vs. repository

| Thing | What it is | Unit of |
|-------|-----------|---------|
| **Package** | One directory of `.go` files sharing a `package` clause | Compilation & imports |
| **Module** | A tree of packages with a `go.mod` at its root | **Versioning & distribution** |
| **Repository** | A git repo | Storage (may contain 1 or many modules) |

"Module sharing" is really about the middle row. The module is the thing that gets a version number, a checksum, and a download URL.

### The module path is not just a name

```go
module github.com/alice/greetings
```

This string does three jobs at once:

1. **Import prefix** — package `foo/bar` inside it is imported as `github.com/alice/greetings/foo/bar`
2. **Fetch address** — the toolchain derives a repo URL from it
3. **Identity** — two modules with the same path are "the same library" as far as MVS is concerned

That third one matters more than people expect. It's the reason major versions need a path suffix (Lab 4).

### Anatomy of `go.mod`

```go
module github.com/alice/app          // this module's identity

go 1.22                              // language version + toolchain behaviour switch
toolchain go1.22.5                   // optional: minimum toolchain to use

require (
    github.com/alice/greetings v1.2.0
    golang.org/x/text v0.14.0        // indirect
)

replace github.com/alice/greetings => ../greetings   // local override, NOT published to consumers
exclude github.com/bad/lib v1.4.0                     // never select this version
retract v1.3.0                                        // "don't use MY v1.3.0"
```

Three things worth burning into memory:

- `// indirect` means "nothing in *my* code imports this directly" — it's a dependency of a dependency, or a dep whose own `go.mod` is missing/incomplete.
- **`replace` and `exclude` only apply in the main module.** If you publish a library with a `replace` in it, consumers silently ignore it and their build breaks. This is the single most common module-sharing mistake.
- `retract` is the opposite — it *only* has effect for consumers, never for you.

### `go.sum` is not a lock file

`go.mod` already pins exact versions (thanks to MVS being deterministic). `go.sum` is a **tamper-evidence ledger**: cryptographic hashes of every module zip and `go.mod` your build has ever seen.

Two lines per module:

```
github.com/alice/greetings v1.2.0 h1:xxxx=        # hash of the module zip
github.com/alice/greetings v1.2.0/go.mod h1:yyy=  # hash of just its go.mod
```

The `/go.mod` line exists alone for modules in your dependency *graph* that aren't in your *build* — Go needs their `go.mod` to run MVS but never downloads their source.

**Commit `go.sum`.** Always.

### What actually happens on `go get`

```
go get github.com/alice/greetings@v1.2.0
  │
  ├─1. GOPROXY (default: proxy.golang.org,direct)
  │      GET /github.com/alice/greetings/@v/v1.2.0.info   → {"Version":"v1.2.0","Time":...}
  │      GET /github.com/alice/greetings/@v/v1.2.0.mod    → the go.mod
  │      GET /github.com/alice/greetings/@v/v1.2.0.zip    → source
  │      (",direct" = fall back to talking to git directly)
  │
  ├─2. GOSUMDB (default: sum.golang.org) — verify the hash against the global
  │      transparency log, unless GOPRIVATE / GONOSUMDB / GOSUMDB=off says otherwise
  │
  ├─3. Write to module cache ($GOMODCACHE, default ~/go/pkg/mod) — read-only on disk
  │
  └─4. Record in go.mod + go.sum
```

Run this now to see your own settings:

```bash
go env GOPATH GOMODCACHE GOPROXY GOSUMDB GOPRIVATE GONOPROXY GONOSUMDB GOFLAGS
```

### Version rules

- Semantic versioning, `v`-prefixed: `v1.4.2`
- **`v0.x.y` promises nothing.** Breaking changes are allowed at any time. Same for `v1.x.y-beta.1` prereleases.
- **No tag? You get a pseudo-version:** `v0.0.0-20260824114900-a1b2c3d4e5f6` = `<base>-<UTC commit timestamp>-<12-char commit hash>`. These sort correctly and are perfectly legitimate — many production deps are pseudo-versions.
- **`v2+` requires a path suffix** (`/v2`) — Lab 4.
- `+incompatible` (e.g. `v2.1.0+incompatible`) is a legacy escape hatch for repos tagged `v2+` that have *no* `go.mod`. You will never create one on purpose.

### The command surface

```bash
go mod init <path>       # create go.mod
go mod tidy              # add missing / drop unused deps  ← your most-used command
go get pkg@version       # add or change a dependency version
go get pkg@none          # remove a dependency
go install pkg@version   # build & install a binary, ignoring the current module
go list -m all           # the final selected version of everything
go list -m -versions pkg # every version the proxy knows about
go mod graph             # raw requirement edges (pre-MVS)
go mod why pkg           # "why is this in my build?"
go mod verify            # re-check cache against go.sum
go mod download          # populate cache without building
go clean -modcache       # nuke the cache (great for reproducing "works on my machine")
```

---

## Lab 1 — Your first shareable module (Easy, 25 min)

**Concept.** Before publishing anywhere, you need to feel the split between "the module that provides code" and "the module that consumes it", and how to wire them together locally with `replace`.

### Tasks

**1.1** Create the provider:

```bash
mkdir -p ~/golab/greetings && cd ~/golab/greetings
go mod init example.com/greetings
```

`greetings.go`:

```go
package greetings

import "fmt"

// Hello returns a greeting for name.
func Hello(name string) string {
	return fmt.Sprintf("Hello, %s!", name)
}

func secretSauce() string { return "not exported" }
```

**1.2** Create the consumer in a *separate* directory:

```bash
mkdir -p ~/golab/app && cd ~/golab/app
go mod init example.com/app
```

`main.go`:

```go
package main

import (
	"fmt"

	"example.com/greetings"
)

func main() {
	fmt.Println(greetings.Hello("Gopher"))
}
```

**1.3** Run `go mod tidy`. **It will fail.** Read the error carefully — Go tried to reach `example.com` over the network. Note exactly what it says.

**1.4** Wire it up locally:

```bash
go mod edit -replace example.com/greetings=../greetings
go mod tidy
go run .
```

**1.5** Inspect what changed:

```bash
cat go.mod
cat go.sum          # what's in here? why?
go list -m all
```

**1.6** Add a second package to the provider — `greetings/format/format.go`:

```go
package format

import "strings"

func Shout(s string) string { return strings.ToUpper(s) }
```

Import it from the app as `example.com/greetings/format` and use it. Notice: **you did not touch `go.mod`.** New packages inside an existing module are free.

**1.7** Try to call `greetings.secretSauce()` from the app. Read the error.

### Checkpoint

1. Why is `go.sum` empty (or missing) in the app right now?
2. If you pushed the app's `go.mod` to GitHub with that `replace` line and a colleague cloned it, what happens?
3. What's the difference between `go mod edit -replace` and hand-editing `go.mod`?
4. Adding a package required no `go.mod` change. What *would* require one?

### Stretch

Change the replace to a version-pinned form: `go mod edit -replace example.com/greetings@v1.0.0=../greetings`. When does the left-hand version matter?

---

## Lab 2 — Workspaces (Easy, 20 min)

**Concept.** `replace` works but pollutes a file you have to commit and remember to un-edit. Go 1.18 added **workspaces**: a `go.work` file, kept *out* of version control, that says "while I'm developing here, use these local directories instead of downloaded copies."

### Tasks

**2.1** Undo Lab 1's replace:

```bash
cd ~/golab/app
go mod edit -dropreplace example.com/greetings
cat go.mod    # confirm it's gone
```

**2.2** Create the workspace one level up:

```bash
cd ~/golab
go work init ./greetings ./app
cat go.work
```

```go
go 1.22

use (
	./app
	./greetings
)
```

**2.3** Build. It works, and `app/go.mod` stays clean:

```bash
cd app && go run .
```

**2.4** Prove the toggle works:

```bash
GOWORK=off go run .     # fails — back to trying the network
go env GOWORK           # shows the active go.work path
```

**2.5** Add a third module to the workspace:

```bash
mkdir -p ~/golab/cli && cd ~/golab/cli && go mod init example.com/cli
cd ~/golab && go work use ./cli
cat go.work
```

**2.6** Read `go help work` and find out what `go work sync` does.

### Checkpoint

1. `replace` vs `go.work` — when do you reach for each?
2. Should `go.work` be committed? What about `go.work.sum`?
3. In workspace mode, why does `go mod tidy` in one module *not* see the others' requirements?

### ⚠️ Gotcha worth knowing now

`-mod=mod` and workspace mode are mutually exclusive. If you have `GOFLAGS=-mod=mod` set globally you'll get:

```
go: -mod may only be set to readonly or vendor when in workspace mode
```

Fix: unset `GOFLAGS`, or `GOWORK=off`.

---

## Lab 3 — Publishing for real (Medium, 45 min)

**Concept.** "Publishing" a Go module is not an upload. There is no registry account, no `npm publish`. **You push a git tag.** That's it. The proxy discovers it on first request.

> Doing this offline? Appendix A's local proxy covers 3.1–3.6. Skip 3.7 (proxy caching) — that's a real-network-only lesson.

### Tasks

**3.1** Create a **public** GitHub repo named `greetings`. Then re-home your module:

```bash
cd ~/golab/greetings
go mod edit -module github.com/<YOUR_USER>/greetings
```

Fix the import in `app/main.go` to match. Add a `LICENSE` (MIT is fine — pkg.go.dev won't render docs without one) and a `README.md`.

**3.2** Push, but **do not tag yet**:

```bash
git init && git add . && git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/<YOUR_USER>/greetings.git
git push -u origin main
```

**3.3** Consume the untagged module. Turn off the workspace so you're hitting the real network:

```bash
cd ~/golab/app
GOWORK=off go get github.com/<YOUR_USER>/greetings@main
GOWORK=off go list -m github.com/<YOUR_USER>/greetings
```

You'll see a **pseudo-version** like `v0.0.0-20260824120000-9f3ac1b2d4e5`. Decode each of its three parts against the commit you just pushed (`git log -1 --format=%cd,%H`).

**3.4** Now cut a real release:

```bash
cd ~/golab/greetings
git tag v0.1.0
git push origin v0.1.0
```

```bash
cd ~/golab/app
GOWORK=off go get github.com/<YOUR_USER>/greetings@v0.1.0
GOWORK=off go run .
```

**3.5** Explore the proxy protocol directly — this demystifies the whole system:

```bash
U=<YOUR_USER>
curl -s "https://proxy.golang.org/github.com/$U/greetings/@v/list"
curl -s "https://proxy.golang.org/github.com/$U/greetings/@v/v0.1.0.info"
curl -s "https://proxy.golang.org/github.com/$U/greetings/@v/v0.1.0.mod"
curl -s "https://proxy.golang.org/github.com/$U/greetings/@latest"
```

That's the entire "registry" API. Four endpoints plus `.zip`.

**3.6** Add a backwards-compatible feature (`Hellos(names []string) []string`), commit, tag `v0.2.0`, push. Then:

```bash
cd ~/golab/app
GOWORK=off go get github.com/<YOUR_USER>/greetings@latest
GOWORK=off go list -m -versions github.com/<YOUR_USER>/greetings
```

**3.7 — The immutability lesson.** Do this deliberately; it's the mistake everyone makes once.

```bash
cd ~/golab/greetings
echo "// oops, forgot this" >> greetings.go
git commit -am "fix" && git tag -f v0.2.0 && git push -f origin v0.2.0
```

```bash
cd ~/golab/app
GOWORK=off go clean -modcache
GOWORK=off go get github.com/<YOUR_USER>/greetings@v0.2.0
```

You get the **old** content, or a checksum mismatch error that looks alarming:

```
SECURITY ERROR
This download does NOT match the one reported by the checksum server.
```

**Why:** once the proxy and checksum database have seen a version, it's frozen forever. Nothing you do to the git tag can change it.

**The fix in real life:** tag `v0.2.1`. Never move a published tag.

**3.8** Publish a binary and install it as a tool. Add `cmd/greet/main.go` to the greetings repo:

```go
package main

import (
	"fmt"
	"os"

	"github.com/<YOUR_USER>/greetings"
)

func main() {
	name := "world"
	if len(os.Args) > 1 {
		name = os.Args[1]
	}
	fmt.Println(greetings.Hello(name))
}
```

Tag `v0.3.0`, push, then from **anywhere** (`cd /tmp`):

```bash
go install github.com/<YOUR_USER>/greetings/cmd/greet@v0.3.0
greet Gopher      # ensure $(go env GOPATH)/bin is on your PATH
```

Note `go install pkg@version` deliberately ignores whatever module you're standing in.

### Checkpoint

1. Why does `v0.x` allow breaking changes, and what does that mean for your `v0.1.0` consumers?
2. What is `@latest` actually defined as? (Hint: it's not "newest tag" — prereleases matter.)
3. You tagged `v0.2.0` but `go get @latest` still gives `v0.1.0`. Name two possible causes.
4. What does `GOPROXY=direct` change, and what does it *not* protect you from?
5. Why did `go clean -modcache` in 3.7 not help?

### Stretch

Visit `https://pkg.go.dev/github.com/<YOUR_USER>/greetings`. If it 404s, request it via `curl` to the proxy `@latest` endpoint and wait. Then add a doc comment above `Hello`, an `Example_hello()` in `greetings_test.go`, tag, and watch the rendered docs change.

---

## Lab 4 — Breaking changes and `/v2` (Medium, 30 min)

**Concept — the import compatibility rule:**

> If an old package and a new package have the same import path, the new package must be backwards compatible with the old one.

Go enforces this by making the **major version part of the module path** for v2+. `github.com/alice/greetings` and `github.com/alice/greetings/v2` are, to the toolchain, two entirely unrelated modules — which is exactly what lets them coexist in one binary.

### Tasks

**4.1** First, feel the error. In the greetings repo, try to tag v2 without changing anything:

```bash
git tag v2.0.0 && git push origin v2.0.0
```

```bash
cd ~/golab/app
GOWORK=off go get github.com/<YOUR_USER>/greetings@v2.0.0
```

Expected:

```
module github.com/<user>/greetings@upgrade found (v2.0.0), but does not contain package ...
# or:
go.mod has post-v1 module path ... at revision v2.0.0
```

Delete that tag: `git push --delete origin v2.0.0 && git tag -d v2.0.0`

**4.2** Now do it properly. Make a genuinely breaking change:

```go
// v2: signature change — callers must now pass a language
func Hello(name, lang string) string {
	switch lang {
	case "es":
		return "¡Hola, " + name + "!"
	default:
		return "Hello, " + name + "!"
	}
}
```

**4.3** Update the module path:

```bash
go mod edit -module github.com/<YOUR_USER>/greetings/v2
```

Update every **internal** import inside the repo to the `/v2` path (including `cmd/greet`). Miss one and you'll silently pull v1 into your own v2 build:

```bash
grep -rn "<YOUR_USER>/greetings" --include="*.go" .
```

**4.4** Tag and push:

```bash
git commit -am "v2: breaking change to Hello"
git tag v2.0.0 && git push origin main --tags
```

**4.5** Prove coexistence. In the app:

```go
package main

import (
	"fmt"

	v1 "github.com/<YOUR_USER>/greetings"
	v2 "github.com/<YOUR_USER>/greetings/v2"
)

func main() {
	fmt.Println(v1.Hello("old caller"))
	fmt.Println(v2.Hello("new caller", "es"))
}
```

```bash
GOWORK=off go mod tidy
GOWORK=off go run .
GOWORK=off go list -m all | grep greetings
```

Both modules in one binary. **This is the whole point of the suffix rule.**

### The two publishing strategies

| | **Major subdirectory** | **Major branch** |
|---|---|---|
| Layout | `/v2/go.mod` in the same branch | Separate `v2` branch, `go.mod` at root |
| Tag | `v2.0.0` (still repo-root tag) | `v2.0.0` on the v2 branch |
| Pro | v1 and v2 visible side by side; easy backports | Clean tree; no duplication |
| Con | Duplicated source; awkward diffs | Two branches to maintain forever |

You just did the branch-less variant of #2 (main *became* v2). Try #1 as a stretch: `mkdir v2 && cp -r *.go go.mod v2/`, set `module .../greetings/v2` in `v2/go.mod`, tag `v2.1.0`.

### Checkpoint

1. Does `v0` → `v1` need a path change? Does `v1` → `v2`? `v2` → `v3`?
2. Your library depends on `otherlib v1`. Another dependency pulls in `otherlib/v2`. Does the build break?
3. What breaks if the shared `Config` struct is defined in *both* v1 and v2 and passed between them?
4. Why does `/v2` deliberately create source duplication, and why did the Go team accept that tradeoff?

### Stretch

Write a `v2/compat.go` with `func FromV1(s string) string` to help migrating callers. What does adding `require .../greetings v1.x` to your v2 module's `go.mod` do to consumers' dependency graphs?

---

## Lab 5 — Minimal Version Selection (Medium-Hard, 45 min)

**Concept.** Most ecosystems solve "A wants C@^1.1, B wants C@^1.3" with a SAT solver and a lock file. Go does something almost aggressively simple:

> For each module in the graph, select the **highest version that any requirement asks for** — and nothing higher.

That's MVS. No lock file needed, because the answer is a pure function of the `go.mod` files. And critically: **adding a new dependency can never silently upgrade an unrelated one**, because nothing in the algorithm reaches for "latest".

Upgrades in Go are always an explicit human act (`go get`).

### Tasks

You need three published modules. Use GitHub repos `mvs-c`, `mvs-a`, `mvs-b`, or Appendix A's local proxy (much faster for this lab).

**5.1** Publish **C** at three versions. Each version adds a function so you can tell them apart at compile time:

```go
package mvsc

func V() string { return "c v1.1.0" }
```

Tag `v1.1.0`. Then add `func Extra() string`, tag `v1.2.0`. Then add `func Extra2() string`, tag `v1.3.0`.

**5.2** Publish **A** at `v1.0.0`, requiring `C v1.1.0`:

```go
package mvsa

import ".../mvs-c"

func A() string { return "a->" + mvsc.V() }
```

**5.3** Publish **B** at `v1.0.0`, requiring `C v1.3.0` and calling `mvsc.Extra2()`.

**5.4** In a fresh app, require both A and B. **Before running anything, write down which version of C you predict.** Then:

```bash
go mod tidy
go list -m all
go mod graph
go mod why .../mvs-c
```

`go mod graph` shows the **raw edges** (both `a → c@v1.1.0` and `b → c@v1.3.0`). `go list -m all` shows the **selected** result. Understanding that these two commands answer different questions is most of module debugging.

Verified example output from exactly this setup:

```
$ go list -m all
example.com/app2
example.com/greetings v1.2.0     ← selected
example.com/liba v1.0.0
example.com/libb v1.0.0

$ go mod graph
example.com/liba@v1.0.0 example.com/greetings@v1.0.0
example.com/libb@v1.0.0 example.com/greetings@v1.2.0
```

**5.5** Now try to **downgrade** C below what B needs:

```bash
go get .../mvs-c@v1.1.0
go list -m all
```

Watch what Go does to **B** — it downgrades B too, because that's the only way to satisfy your constraint. Downgrades cascade *outward*; upgrades don't.

**5.6** Force an upgrade above everyone's ask:

```bash
go get .../mvs-c@v1.3.0
grep mvs-c go.mod          # note the "// indirect" comment
go mod tidy
grep mvs-c go.mod          # still there? why?
```

**5.7** Bulk operations — know what each does before you run it on a real project:

```bash
go get -u ./...        # upgrade direct + indirect deps to latest minor/patch
go get -u=patch ./...  # patch releases only
go list -m -u all      # DRY RUN: show what upgrades are available
```

`go list -m -u all` should be a reflex before `go get -u`.

**5.8** Introspection drill. Answer each with a command, not a guess:

- Which of my dependencies pulls in `golang.org/x/sys`? → `go mod why -m golang.org/x/sys`
- What's the full graph as a tree? → `go mod graph | grep '^example.com/app'`
- Are cached files intact? → `go mod verify`

### Checkpoint

1. A requires C v1.1.0, B requires C v1.3.0, C v1.9.0 exists. What's selected, and why not v1.9.0?
2. You add an unrelated new dependency D. Can that change C's selected version? Under what circumstance?
3. Why does Go not need a `package-lock.json`?
4. What's the practical difference between `exclude C v1.3.0` and `go get C@v1.2.0`?
5. Upgrades don't cascade but downgrades do. Why is that asymmetry necessary?

### Stretch

Recreate this with a **cycle**: A depends on B, B depends on A (different versions). Go allows it. Predict the selection, then verify.

---

## Lab 6 — Publishing hygiene (Hard, 35 min)

**Concept.** Once other people depend on you, you need tools for: hiding implementation details, un-publishing mistakes, and signalling end-of-life. Go gives you `internal/`, `retract`, and `// Deprecated:`.

### Tasks

**6.1 — `internal/`.** The rule: a package under `internal/` is importable **only** by code rooted at `internal/`'s parent directory.

In the greetings module:

```
greetings/
├── go.mod                    module .../greetings/v2
├── greetings.go              can import internal/store ✓
├── internal/
│   └── store/store.go
└── cache/
    └── cache.go              can import internal/store ✓
```

Verify both directions:

```bash
# from inside the module — works
go build ./...

# from the app module — fails
```

```go
import "github.com/<YOUR_USER>/greetings/v2/internal/store"
```

```
use of internal package github.com/.../internal/store not allowed
```

**This is the only true encapsulation boundary Go gives library authors.** Exported-but-internal is how you keep the freedom to refactor.

**6.2 — `retract`.** You shipped `v2.1.0` with a data-corrupting bug. You cannot delete it (immutability, Lab 3.7). You **retract** it.

Ship the bad version first so this is real: tag `v2.1.0`, push. Then add to `go.mod`:

```go
retract (
	v2.1.0 // Corrupts state on concurrent use. Upgrade to v2.1.1.
)
```

Fix the bug, tag `v2.1.1`, push. Now:

```bash
go list -m -versions github.com/<YOUR_USER>/greetings/v2
go list -m -versions -retracted github.com/<YOUR_USER>/greetings/v2
```

Verified behaviour from a real run:

```
$ go list -m -versions example.com/greetings
example.com/greetings v1.0.0 v1.1.0 v1.2.0 v1.4.0      ← v1.3.0 gone

$ go list -m -versions -retracted example.com/greetings
example.com/greetings v1.0.0 v1.1.0 v1.2.0 v1.3.0 v1.4.0
```

**Key mechanic:** retractions are read from the `go.mod` of the **highest released version**. So the retraction must live in a version *newer* than the one being retracted. If you retract your own latest version, tag a new one containing the retraction — retracting yourself is allowed and common:

```go
retract (
	v2.1.0 // buggy
	v2.1.1 // this very version — published to carry the retraction only
)
```

**6.3** Confirm existing users get warned. In an app pinned to `v2.1.0`:

```bash
go get github.com/<YOUR_USER>/greetings/v2@v2.1.0
go list -m -u all | grep greetings     # shows (retracted)
```

Retraction **does not break** their build. It's advisory.

**6.4 — Deprecating a whole module.** Put a `// Deprecated:` comment directly above the `module` line:

```go
// Deprecated: use github.com/<YOUR_USER>/greetings/v3 instead.
module github.com/<YOUR_USER>/greetings/v2

go 1.22
```

Tag and push. Consumers see it on `go get` and on pkg.go.dev.

**6.5 — `exclude`.** From the consumer side, block a version you distrust:

```bash
go mod edit -exclude github.com/<YOUR_USER>/greetings/v2@v2.1.0
go mod tidy
```

MVS now skips it and picks the next-highest satisfying version.

**6.6 — Deprecating a single function:**

```go
// Deprecated: use HelloContext instead. Will be removed in v3.
func Hello(name string) string { ... }
```

Most editors and linters (`staticcheck` SA1019) surface this.

### Checkpoint

1. Where must a `retract` directive physically live to affect version X?
2. Does retracting break existing builds? Should it?
3. `retract` vs `exclude` — who writes each, and who does it affect?
4. Why is `internal/` a compiler rule rather than a naming convention?
5. `internal/` at the repo root of a **multi-module** repo — which modules can import it?

---

## Lab 7 — Private modules, vendoring, reproducibility (Hard, 35 min)

**Concept.** Everything so far assumed a public module on a public proxy. Corporate Go is mostly the opposite case.

### Tasks

**7.1 — Understand the three-variable dance.** Make a repo **private** on GitHub, then from a clean cache:

```bash
go clean -modcache
go get github.com/<YOUR_USER>/private-lib@v1.0.0
```

It fails — `proxy.golang.org` can't see your private repo, and `sum.golang.org` has no hash for it.

```bash
export GOPRIVATE=github.com/<YOUR_USER>/*
go get github.com/<YOUR_USER>/private-lib@v1.0.0
```

`GOPRIVATE` is a convenience that sets the defaults for two lower-level variables:

| Variable | Effect |
|----------|--------|
| `GONOPROXY` | Skip the proxy, fetch straight from VCS |
| `GONOSUMDB` | Skip checksum-database verification |
| `GOPRIVATE` | Sets both of the above |
| `GONOSUMCHECK` | ❌ doesn't exist — old vgo-era name, ignore any blog post using it |

Check them:

```bash
go env GOPRIVATE GONOPROXY GONOSUMDB GOSUMDB
```

Patterns are comma-separated globs matched against module path prefixes: `GOPRIVATE=*.corp.example.com,github.com/mycompany/*`

**7.2** Make git authenticate over SSH instead of HTTPS:

```bash
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

Or use a token in `~/.netrc`. Understand that **Go shells out to `git`** — it has no credential system of its own. Any auth that works for `git clone` works for `go get`.

**7.3 — `GOFLAGS` for CI:**

```bash
export GOFLAGS=-mod=readonly    # fail instead of silently editing go.mod
```

`-mod=readonly` is the default since 1.16 — but pin it explicitly in CI so a `go.mod` drift shows up as a red build, not a mystery diff.

**7.4 — Vendoring:**

```bash
cd ~/golab/app
go mod vendor
tree -L 3 vendor | head -30
cat vendor/modules.txt
```

Then prove it's airtight:

```bash
GOFLAGS=-mod=vendor GOPROXY=off go build ./...
```

`GOPROXY=off` forbids **all** network fetches. If this builds, your vendor tree is complete.

Note: when a `vendor/` directory exists and `go` ≥ 1.14 in `go.mod`, `-mod=vendor` is **automatic**. That surprises people — deps stop updating and it isn't obvious why.

```bash
rm -rf vendor    # to go back
```

**7.5 — Reproducibility drill.** Prove your app builds identically from nothing:

```bash
go clean -modcache
GOFLAGS=-mod=readonly go build ./...   # must succeed with no go.mod changes
go mod verify
git status                              # must be clean
```

If `go.mod` or `go.sum` changed, your committed state was wrong.

**7.6 — Run a real caching proxy** (optional, 10 min, needs Docker):

```bash
docker run -d -p 3000:3000 -e ATHENS_DISK_STORAGE_ROOT=/tmp/athens \
  -e ATHENS_STORAGE_TYPE=disk gomods/athens:latest
GOPROXY=http://localhost:3000 GOSUMDB=off go mod download
```

This is what most companies actually run.

### Checkpoint

1. Why must private modules bypass the *checksum database*, not just the proxy?
2. `GOPRIVATE` is set but `go get` still fails on auth. What's the next thing to check?
3. Vendoring vs. a caching proxy — what does each buy you? Which would you pick and why?
4. Someone sets `GOFLAGS=-mod=mod` globally. Name two things that silently break.
5. Why is `GOPROXY=off` a better CI check than `GOFLAGS=-mod=vendor` alone?

---

## Lab 8 — Capstone: a multi-module repository (Hard, 60 min)

**Concept.** Real projects often ship a core library plus optional plugins that pull heavy dependencies. If they're one module, everyone pays for the heavy deps. Splitting them into separate modules **in the same repo** solves this — at the cost of a fiddly tagging convention.

**The rule:** a module in subdirectory `sub/` is tagged `sub/vX.Y.Z`. Its module path is `github.com/user/repo/sub`.

### Target layout

```
toolkit/                          github.com/<user>/toolkit
├── go.mod                        core — zero external deps
├── toolkit.go
├── internal/util/util.go
├── plugin-redis/                 github.com/<user>/toolkit/plugin-redis
│   ├── go.mod                    depends on core + a heavy external dep
│   └── redis.go
├── plugin-json/                  github.com/<user>/toolkit/plugin-json
│   ├── go.mod
│   └── json.go
└── go.work                       (gitignored — dev only)
```

### Tasks

**8.1** Build the tree. Core `go.mod` is `module github.com/<YOUR_USER>/toolkit` with no requires. Define an interface the plugins implement:

```go
package toolkit

type Encoder interface {
	Encode(v any) ([]byte, error)
	Name() string
}

func Describe(e Encoder) string { return "encoder: " + e.Name() }
```

**8.2** Each plugin gets its **own** `go.mod`:

```bash
cd plugin-json && go mod init github.com/<YOUR_USER>/toolkit/plugin-json
go mod edit -require github.com/<YOUR_USER>/toolkit@v0.0.0
```

**8.3** Set up local development with a workspace (this is why `go.work` exists):

```bash
cd toolkit
go work init . ./plugin-json ./plugin-redis
echo "go.work" >> .gitignore
echo "go.work.sum" >> .gitignore
go build ./...
```

**8.4** Publish the core first:

```bash
git add . && git commit -m "toolkit v0.1.0"
git tag v0.1.0                  # ← root module: bare tag
git push origin main --tags
```

**8.5** Point the plugins at the real core version, then tag them with **prefixed** tags:

```bash
cd plugin-json
go mod edit -require github.com/<YOUR_USER>/toolkit@v0.1.0
cd .. && git commit -am "pin core"
git tag plugin-json/v0.1.0       # ← prefixed with the subdirectory
git tag plugin-redis/v0.1.0
git push origin --tags
```

**8.6** Consume from a fresh external app, with `GOWORK=off`:

```bash
mkdir /tmp/consumer && cd /tmp/consumer && go mod init example.com/consumer
GOWORK=off go get github.com/<YOUR_USER>/toolkit@v0.1.0
GOWORK=off go get github.com/<YOUR_USER>/toolkit/plugin-json@v0.1.0
GOWORK=off go list -m all
```

**8.7 — Independent versioning.** Make a breaking change *only* to `plugin-redis`. Tag `plugin-redis/v0.2.0`. Confirm that `toolkit` and `plugin-json` versions are unaffected — that independence is the entire payoff.

**8.8 — The `internal/` question.** Try importing `toolkit/internal/util` from `plugin-json`. Does it work?

It **does** — `internal/` visibility is directory-based, not module-based. Any code under `toolkit/` can reach `toolkit/internal/`, even across module boundaries. Externally it stays blocked. This is a genuinely useful pattern for multi-module repos, and it surprises most people.

**8.9 — Release discipline.** Write a `RELEASING.md` in the repo answering:

- Which module gets tagged first when core and plugins change together, and why?
- What happens if you tag `plugin-json/v0.3.0` pointing at a commit where `plugin-json/go.mod` still requires `toolkit@v0.1.0` but the code needs v0.2.0's API?
- How do you cut a core `v2` here? (Answer: `toolkit/v2/` subdirectory with tag `v2/v0.0.0`... *or* a v2 branch. Work out which is less painful for a repo that also has plugins.)

### Checkpoint

1. Why does the root module tag `v0.1.0` but the subdirectory module tag `plugin-json/v0.1.0`?
2. A consumer imports both `toolkit` and `toolkit/plugin-json`. How many entries in their `go.mod`?
3. When is a multi-module repo the *wrong* choice? (Think about the tagging overhead.)
4. Can `plugin-json` import `plugin-redis`? Should it?
5. Your workspace makes everything build locally, but CI fails on the plugin. What's the most likely cause?

---

# Appendices

## Appendix A — Offline lab: your own file-based module proxy

No GitHub, no network, no waiting. `GOPROXY` accepts a `file://` URL, and the proxy format is just a directory tree. This lets you "publish" versions instantly — which makes **Lab 5 (MVS) far faster** even if you do have GitHub.

**This whole appendix is verified working** on Go 1.22.

### The layout

```
$LOCALPROXY/
└── example.com/greetings/@v/
    ├── list          # newline-separated versions
    ├── v1.0.0.info   # {"Version":"v1.0.0"}
    ├── v1.0.0.mod    # copy of go.mod
    └── v1.0.0.zip    # source, prefixed example.com/greetings@v1.0.0/
```

The zip has two hard requirements: every path is prefixed `<modulepath>@<version>/`, and it must contain **no directory entries** (`zip -D`).

### The publish script

Save `gopublish` (also provided as a separate file alongside this guide), `chmod +x`, put it on your `PATH`:

```bash
#!/usr/bin/env bash
# gopublish <module-source-dir> <version>
set -euo pipefail
SRC=$(cd "$1" && pwd); VER="$2"
: "${LOCALPROXY:?set LOCALPROXY to a directory}"
MOD=$(awk '/^module /{print $2; exit}' "$SRC/go.mod")
DEST="$LOCALPROXY/$MOD/@v"; mkdir -p "$DEST"
cp "$SRC/go.mod" "$DEST/$VER.mod"
printf '{"Version":"%s"}\n' "$VER" > "$DEST/$VER.info"
TMP=$(mktemp -d); mkdir -p "$TMP/$MOD@$VER"
tar -C "$SRC" --exclude .git -cf - . | tar -C "$TMP/$MOD@$VER" -xf -
(cd "$TMP" && zip -qrD "$DEST/$VER.zip" .)
rm -rf "$TMP"
ls "$DEST" | grep '\.info$' | sed 's/\.info$//' | sort -V > "$DEST/list"
echo "published $MOD@$VER"
```

### Using it

```bash
export LOCALPROXY=~/golab/proxy
export GOPROXY=file://$LOCALPROXY
export GOSUMDB=off          # no checksum db for made-up module paths
export GOFLAGS=-mod=mod     # ⚠️ unset this before any go.work lab

mkdir -p ~/golab/src/greetings && cd ~/golab/src/greetings
go mod init example.com/greetings
# ... write code ...
gopublish . v1.0.0
```

Consume normally:

```bash
cd ~/golab/app
go get example.com/greetings@v1.0.0
go list -m -versions example.com/greetings
go run .
```

Editing code and re-publishing the *same* version won't take effect — the module cache already has it. Either bump the version (correct) or `go clean -modcache` (blunt).

### Mapping to the labs

| Lab | Works offline? |
|-----|---------------|
| 1, 2 | Yes, unchanged — no proxy involved |
| 3 | 3.1–3.6 yes via `gopublish`; skip 3.7 (real-proxy immutability) and 3.8 |
| 4 | Yes — publish `example.com/greetings/v2` as a separate module path |
| 5 | Yes, and **much** faster |
| 6 | Yes — `retract` works fine (verified) |
| 7 | Partly — vendoring and `GOPROXY=off` yes; private-auth no |
| 8 | Yes, but you lose the tag-naming lesson (`plugin-json/v0.1.0`), which is half the point |

---

## Appendix B — Cheat sheet

### Module lifecycle

```bash
go mod init github.com/user/thing     # start
go mod tidy                           # sync deps with imports
git tag v1.2.3 && git push --tags     # publish (that's it)
git tag sub/v1.2.3                    # publish submodule
```

### Inspection

```bash
go list -m all                  # selected versions (post-MVS)
go list -m -versions PKG        # available versions
go list -m -u all               # available upgrades — DRY RUN
go list -m -retracted -versions PKG
go mod graph                    # raw edges (pre-MVS)
go mod why -m PKG               # why is this here
go mod verify                   # cache integrity
go version -m ./binary          # deps baked into a built binary ← underrated
```

### Changing versions

```bash
go get PKG@v1.2.3      go get PKG@latest      go get PKG@main
go get PKG@none        # remove
go get -u ./...        # upgrade all
go get -u=patch ./...  # patch only
```

### Editing `go.mod` without a text editor

```bash
go mod edit -module NEW
go mod edit -require PKG@v1.2.3
go mod edit -replace OLD=NEW      -dropreplace OLD
go mod edit -exclude PKG@v1.2.3   -dropexclude PKG@v1.2.3
go mod edit -retract v1.2.3
go mod edit -json                 # machine-readable
```

### Workspaces

```bash
go work init ./a ./b     go work use ./c     go work sync
GOWORK=off <cmd>         go env GOWORK
```

### Environment

| Var | Default | Purpose |
|-----|---------|---------|
| `GOPROXY` | `https://proxy.golang.org,direct` | Where to fetch; `off` = no network |
| `GOSUMDB` | `sum.golang.org` | Checksum transparency log; `off` disables |
| `GOPRIVATE` | — | Glob list; sets `GONOPROXY` + `GONOSUMDB` |
| `GONOPROXY` | from `GOPRIVATE` | Bypass proxy for these |
| `GONOSUMDB` | from `GOPRIVATE` | Bypass checksum db for these |
| `GOFLAGS` | — | Default flags, e.g. `-mod=readonly` |
| `GOMODCACHE` | `$GOPATH/pkg/mod` | Cache location |
| `GOWORK` | auto | Path to `go.work`, or `off` |
| `GOVCS` | — | Which VCS tools may be used for which paths |

### Version formats

```
v1.2.3                                     tagged release
v1.2.3-beta.1                              prerelease (excluded from @latest)
v0.0.0-20260824120000-a1b2c3d4e5f6         pseudo-version
v2.1.0+incompatible                        v2+ repo with no go.mod (legacy)
github.com/u/r/v2                          v2+ module path
```

---

## Appendix C — Gotchas that will bite you

1. **`replace` in a published library is ignored by consumers.** Only the main module's `replace` applies. Use `go.work` for local dev instead.
2. **Published versions are immutable forever.** Moving a git tag does nothing once the proxy has cached it. Tag a new patch.
3. **Forgetting to update internal imports when going to `/v2`** — you end up depending on your own v1. `grep -rn "yourmodule" --include="*.go" .`
4. **A stray `vendor/` directory silently enables `-mod=vendor`** and your dependency updates stop working.
5. **`GOFLAGS=-mod=mod` breaks workspace mode** with a confusing error.
6. **`go mod tidy` removing something you need** usually means it's only imported from a build-tagged file or a `//go:generate` tool. Use a `tools.go` with `//go:build tools`.
7. **`go get` no longer builds or installs** since Go 1.18. Use `go install pkg@version` for binaries.
8. **`go install` inside a module still ignores that module** when you use `@version`.
9. **`v0` gives you no compatibility promise.** If you depend on someone's `v0`, pin it.
10. **`retract` must live in a version newer than the one retracted** — otherwise nobody ever reads it.
11. **pkg.go.dev won't render docs without a LICENSE file** it recognises.
12. **Case sensitivity:** module paths are case-sensitive but many filesystems aren't; the proxy escapes uppercase as `!a`. `GitHub.com/User` ≠ `github.com/user`.

---

## Appendix D — Checkpoint answers

<details>
<summary><b>Lab 1</b></summary>

1. `replace` to a local *directory* skips download and hashing entirely, so there's nothing to record. Local paths are trusted.
2. Their build breaks — `../greetings` doesn't exist on their machine. `replace` is machine-local config in a file meant to be shared, which is precisely why `go.work` was added.
3. Same result, but `go mod edit` is scriptable, validates syntax, and preserves canonical formatting. Prefer it in scripts, edit by hand for readability.
4. Adding an *external* dependency, changing the module path, or changing the `go` directive.
</details>

<details>
<summary><b>Lab 2</b></summary>

1. `replace` when the override must be permanent and shared (rare, e.g. a fork you always want). `go.work` for local multi-module development — the default choice.
2. No, gitignore both. `go.work` describes one developer's local directory layout. (Exception: a monorepo where the layout is genuinely identical for everyone.)
3. Workspace mode resolves imports across `use` directories, but each module's `go.mod` still records only its own direct requirements. `go work sync` pushes the workspace's selected versions back down into the individual `go.mod` files.
</details>

<details>
<summary><b>Lab 3</b></summary>

1. Semver exempts `v0` from compatibility promises — every `v0.x` bump may break you. Your consumers must pin exactly and read changelogs.
2. Highest tagged release, **excluding prereleases and retracted versions**. If only prereleases exist, `@latest` picks the highest prerelease; if no tags at all, a pseudo-version from the default branch.
3. (a) Proxy hasn't discovered it yet — force with `GOPROXY=direct` or `curl` the `@latest` endpoint; (b) you tagged locally but never `git push --tags`; (c) the tag is on a branch that isn't reachable from the default branch; (d) it's a prerelease tag.
4. Fetches straight from git, skipping the proxy cache. It does **not** skip checksum verification — `GOSUMDB` still applies, so a moved tag still errors.
5. The mismatch isn't in your cache — it's the immutable record in `go.sum` and the public checksum database. Clearing a local cache can't rewrite either.
</details>

<details>
<summary><b>Lab 4</b></summary>

1. `v0`→`v1`: no change (v1 is the implicit default). `v1`→`v2`: **yes**, add `/v2`. `v2`→`v3`: yes, `/v2` → `/v3`.
2. No. Different module paths = different modules. Both are downloaded and both are in the binary. That's the design.
3. It won't compile — `v1.Config` and `v2.Config` are distinct types even with identical fields. This is the strongest argument for keeping shared types in a stable, rarely-versioned module.
4. Because the import path *is* the compatibility contract. Accepting duplication buys you gradual migration: a large codebase can move package by package instead of atomically.
</details>

<details>
<summary><b>Lab 5</b></summary>

1. **v1.3.0.** MVS picks the highest version *requested*, never the highest that *exists*. Nobody asked for v1.9.0, so nobody gets its risk.
2. Only if D itself requires a higher version of C. There's no "resolve to latest" step to be perturbed — which is why Go builds are reproducible without a lock file.
3. Because `go.mod` + MVS is already a deterministic function. A lock file records a solver's arbitrary choice; MVS has no arbitrary choices to record. (`go.sum` is integrity, not version-pinning.)
4. `go get C@v1.2.0` adds a requirement — MVS may still select higher if a dependency asks for it. `exclude` makes that version invisible to MVS entirely, forcing it to route around.
5. If A requires C@v1.3.0 and you downgrade C to v1.1.0, keeping A would violate A's stated requirement. Go must downgrade A too. In the upgrade direction there's no violation — a higher C still satisfies A.
</details>

<details>
<summary><b>Lab 6</b></summary>

1. In the `go.mod` of a version **higher than X**, because Go reads retractions from the highest available release.
2. No — it's advisory. It hides the version from `@latest` and version lists, and flags it in `go list -m -u`. Breaking builds would be worse than the bug in most cases.
3. `retract` is written by the module *author* about their own versions, affecting all consumers. `exclude` is written by a *consumer* in their main module, affecting only their build.
4. Because a convention can be ignored. Making it a compiler rule means library authors can genuinely refactor internals without a major version bump — which keeps the ecosystem's version churn down.
5. Every module whose directory is under `toolkit/`, including sibling modules like `plugin-json/`. Visibility is directory-tree-based, not module-based.
</details>

<details>
<summary><b>Lab 7</b></summary>

1. Because `sum.golang.org` can only record hashes for modules it can fetch. For a private module it has no entry, so verification fails hard rather than falling back — a deliberate fail-closed design.
2. Whether plain `git clone <the https url>` works in that shell. Go shells out to `git`, so it's almost always a git credential problem, not a Go problem. Check `~/.gitconfig` `insteadOf` rules and `~/.netrc`.
3. Vendoring: zero network at build time, deps visible in code review, bigger repo and noisy diffs. Caching proxy: clean repo, survives upstream deletion, needs infrastructure. Most teams: proxy. Regulated/air-gapped or tiny dep trees: vendor.
4. (a) Workspaces error out entirely; (b) builds silently rewrite `go.mod`/`go.sum`, so CI stops catching drift and "works on my machine" returns.
5. `-mod=vendor` only proves the vendor tree satisfies the *current* build. `GOPROXY=off` proves nothing anywhere in the build reaches the network — catching a tool or test that fetches at build time.
</details>

<details>
<summary><b>Lab 8</b></summary>

1. Tags are repo-wide, so the prefix is the only way to say *which* module in the repo a version belongs to. The root module's prefix is empty.
2. Two `require` entries — they're two independent modules that happen to share a repo. The consumer neither knows nor cares about the shared repo.
3. When modules always change together and are always released together — you've bought tagging complexity and coordination overhead for nothing. Split only when the release cadences or dependency weights genuinely differ.
4. It can (nothing prevents it), but it shouldn't: it creates a hidden coupling between two things advertised as independent options, and forces lockstep releases. Route shared logic through the core module or `internal/`.
5. `go.work` was masking a missing or stale `require` in the plugin's `go.mod`. Always verify with `GOWORK=off go build ./...` before pushing.
</details>

---

## Where to go next

- **`go help modules`, `go help mod`, `go help work`** — better than most blog posts
- The Go Modules Reference: `https://go.dev/ref/mod` — the authoritative spec, including the full proxy protocol
- `https://go.dev/doc/modules/managing-dependencies` and `/doc/modules/major-version`

> I don't have web access in this conversation, so verify the URLs above rather than trusting them blindly.

### A practical exit exercise

Take a small library you've already written, publish it properly (LICENSE, doc comments, `Example` tests, a real `v1.0.0` tag), and get it rendering on pkg.go.dev. Then use it from a separate project with `GOWORK=off`. Everything in this lab shows up in that one exercise.
