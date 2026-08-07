# Generala — Laboratorio I historical project

> A preserved 2020 university project implementing the Generala dice game in C++. It is maintained as learning history, not as an active or portable application.

## Project intent

The exercise explores procedural C++, arrays, scoring rules, random dice rolls, console rendering and one/two-player game flows.

## Source-verified capabilities

- one-player and two-player modes;
- dice generation and reroll flow;
- scoring and repeated-number evaluation;
- console frames and dice drawing;
- Code::Blocks project metadata;
- `rlutil.h`-based terminal interaction.

No automated test or runtime verification was performed during the repository-organization review.

## Historical source-of-record role

This repository contains 46 commits and every blob present in the separate `Generala-Lab1-UTN-` export. It is therefore the source of record for the project's history, even though the repository itself needs cleanup before it could be maintained again.

## Known repository limitations

### Case-colliding headers

Git tracks both:

```text
Generala/FUNCIONES_GENERALA.H
Generala/FUNCIONES_GENERALA.h
```

They contain different revisions. Case-insensitive filesystems such as the default Windows filesystem cannot check out both reliably. This repository should not be described as portable until one canonical filename and implementation is selected.

### Generated artifacts

The repository versions historical build output and IDE state, including:

- `.exe` binaries;
- `.o` object files;
- Code::Blocks `.depend` and `.layout` files.

These artifacts are preserved for history but would normally be removed from an actively maintained source repository.

### Reproducibility

- no automated tests were observed;
- no CI workflow was observed;
- no reproducible compiler/toolchain instructions were observed;
- no project-level license was observed.

## Safe revival path

If this project is revived:

1. choose one canonical header casing and merge any required differences;
2. remove generated binaries, object files and personal IDE state on a separate branch;
3. add a `.gitignore` and explicit compiler requirements;
4. add scoring tests before changing game rules;
5. verify one-player and two-player flows on the intended operating systems;
6. add a license.

## Related repository

`Generala-Lab1-UTN-` is a one-commit export containing eight blobs that are already present here. It should be treated as a duplicate historical snapshot rather than a second active implementation.

## License

No project-level license is currently declared. All rights remain with the repository owner unless a license is added.
