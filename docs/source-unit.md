# Eidolon source package

The independently versioned source package starts at `v1-rc.1`. Keep
[version](../version) and the [project manifest](../djinn.anomalous-grimoire-eidolon.nildata)
in sync. The exact Anomalous gitlink determines which commit a system
build uses. See the [Anomalous repository](https://github.com/exec-software/exec-anomalous)
for the integration history. To adopt or roll back this component, review
the source commit and the corresponding parent pin together.

The draft-1 trace format and profile limits are part of this unit. The
reference codec and its fixtures are the first compatibility check.
Publishing a stable format requires reviewed cross-implementation traces,
resource-limit results on the intended hosts and a documented migration path
for existing recordings. No guest image parses this format.

## Package this checkout

Use the [Execute Starter Kit](https://github.com/exec-software/exec) with the `project-unit` driver.
Set `KIT` to that separate starter checkout. On x86-64 Linux, run the
following from this component’s root.

```sh
"$KIT/.execute/djinn.an" check --project "$PWD"
"$KIT/.execute/djinn.an" package --project "$PWD"
```

The package contains source, documentation and the license. Put matching
NIL tools on `PATH` before building the standalone example.

```sh
"$KIT/.execute/djinn.an" build --project "$PWD"
"$KIT/.execute/djinn.an" test --project "$PWD"
```

The build emits `eidolon-cli.nil`. The test command exercises the independent Python reference and does not require the generated CLI.

## Source history

The [source notice](../notice.md) identifies the original public revision.
The [Anomalous source model](https://github.com/exec-software/exec-anomalous/blob/main/docs/adr/0172-adopt-the-gigarepo-layout-and-the-grimoire-term.md)
separates component qualification from
the operating system’s release. A release candidate remains a preview until
the unit’s checks and independent review are complete.
