# Profile — customer customization zone

**Package**: `@nyxtools-inc/nyx-controlplane`
**Owner**: `controlplane/core/profile_zone.py` (resolver), `nyx-controlplane profile` (read-only CLI)

The profile states how a customer works: which forge, how a PR lands, which checks
matter, which test command the procedure names, which extra review steps exist and
where worktrees live. It is a customization zone, not a permission surface. Nothing
here grants or denies an action: landing switches stay in `.nyxtools/gates.json`
(`docs/LANDINGGATES.md`), and an absent or invalid profile never blocks anything.

ControlPlane owns the schema, the layers and their resolution. Other packages read the
resolved result only. The Workflow package uses it to show the route and the next
command; it never enforces a profile value.

---

## Layers

| Layer | Path | Role |
|:---|:---|:---|
| Project | `<repository root>/.nyxtools/profile.json` | Team-wide default, reviewed through PRs |
| Operator | `~/.config/nyxtools/nyx-controlplane/profile.json` | This seat's own additions; wins per key |

Resolution starts from the defaults below, applies the project layer, then the operator
layer. A layer that is unreadable, not JSON or not `nyx-profile/v1` is ignored as a
whole and named in `notes`. Inside a valid layer, a key with an invalid value or an
unknown key is ignored alone and named in `notes`. Text values are one printable UTF-8
line of at most 512 characters; duplicate keys make the layer invalid. `notes` and
`layers` name absolute paths (they may include the home directory).

## Schema `nyx-profile/v1`

```json
{
  "schema": "nyx-profile/v1",
  "forge": "auto",
  "landing": "auto",
  "checks": "auto",
  "tests": "npm test",
  "review": ["cross-model audit before merge"],
  "worktrees": {"W2_ACTIVE_ROOT": "~/worktrees/active"}
}
```

| Key | Values | Default | Meaning |
|:---|:---|:---|:---|
| `forge` | `auto` \| `github` \| `origin` | `auto` | Where PRs live. `auto` reads the `origin` remote. |
| `landing` | `auto` \| `merge-queue` \| `merge` \| `auto-merge` \| `human` | `auto` | How a PR lands. `auto` follows what the forge observably offers. |
| `checks` | `auto` \| list of check names | `auto` | Which PR checks the procedure waits for. `auto` = the forge's required checks. |
| `tests` | one command line \| `null` | `null` | The repository's test command, shown in the procedure. Never executed by ControlPlane or Workflow. |
| `review` | list of short step descriptions | `[]` | Extra review steps the procedure names (for example a seat's cross-model audit). |
| `worktrees` | object of `W0_ROOT` / `W1_ROOT` / `W2_ACTIVE_ROOT` path strings | `{}` | Worktree roots. |

## Read it

```sh
nyx-controlplane profile          # one line per key with its source
nyx-controlplane profile --json   # {"schema", "values", "sources", "layers", "notes", "digests"}
```

`sources` names `default`, `project` or `operator` for every key; `layers` maps each
layer path to `absent`, `valid` or `invalid`; `digests` maps each layer path to the
SHA-256 of the bytes the resolver read (at most the first 64 KiB and one byte) or `absent`,
and omits a layer it could not read, so a reader can tell whether the bytes there now are
the ones resolved.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
