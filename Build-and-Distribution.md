# Build and Distribution

This page explains how to build, inspect, and validate SoulMap AI distribution artifacts while preserving the repository's packaging contracts.

## Core Principle

**The repository source is authoritative. Distribution artifacts are generated outputs that must be validated against the intended packaging rules.**

A successful build does not automatically prove that an artifact contains the correct files, excludes internal-only content, or matches the current source.

## 1. Build Responsibilities

The build process may produce different artifacts for different consumption contexts.

Before building, identify:

- The intended artifact and its purpose.
- The supported build command.
- The expected file inclusion and exclusion rules.
- The validation checks required for that artifact.

Do not assume that every artifact contains the same files or serves the same runtime environment.

## 2. Distribution Boundaries

Follow the current repository contract when determining which files belong in each artifact.

### Claude Skill Artifact

The `.skill` artifact follows the repository's Claude skill packaging rules.

Verify that its contents match the intended skill structure and include the metadata required by the current contract.

Do not add indexes, README files, or other files to the shipped skill merely for symmetry with the repository layout.

### SoulMap AI ZIP Artifact

The ZIP artifact follows its own inclusion and exclusion rules.

Inspect the resulting archive to confirm that the expected runtime knowledge and supporting files are present and that excluded internal-only content has not been included.

### Python Wheel and Source Distribution

Python wheel and source distribution artifacts may serve local tooling or other supported Python workflows.

Verify their purpose and packaging configuration before changing what they contain. Do not assume they are interchangeable with the Claude skill or ZIP artifacts.

### Documentation and Internal Templates

Repository documentation and internal templates may be intentionally excluded from shipped artifacts.

Do not change packaging rules simply to make every artifact contain the same files. Inclusion decisions should follow the artifact's intended contract.

## 3. Build Workflow

Use the repository's documented build commands and current configuration.

A typical workflow is:

1. Inspect the current branch and working-tree state.
2. Read the repository contract and relevant build configuration.
3. Confirm which artifact is being built.
4. Run the documented build command.
5. Inspect the artifact contents.
6. Run applicable integrity, manifest, and packaging checks.
7. Review the source diff and generated outputs.
8. Record the verified results and any unresolved issues.

Do not edit generated artifacts as a substitute for fixing their source or build configuration.

## 4. Common Commands

The following commands are documented project entry points when supported by the current checkout:

```bash
uv run soulmap build
uv run soulmap library-manifest
```

Use the current CLI help and repository documentation to determine supported options and the expected output paths.

Do not assume that these commands produce every distribution format.

## 5. Artifact Inspection

For each artifact, verify the properties relevant to its contract:

- Expected files are present.
- Internal-only files are excluded where required.
- Canonical knowledge and runtime components are packaged correctly.
- File paths and directory structure match consumer expectations.
- Generated manifests and integrity checks are consistent.
- No stale output is mistaken for a newly built artifact.

When a check reports a mismatch, determine whether the cause is an outdated artifact, an incorrect build rule, an incorrect manifest, or an intentional packaging difference.

## 6. Reproducibility and Source Integrity

Builds should be traceable to the source and configuration used to produce them.

When the repository provides checks for artifact hashes, manifests, or source consistency, run the applicable checks.

Do not update an expected hash simply to silence a mismatch. First establish whether the artifact was correctly generated from the intended source.

## 7. Packaging Changes

Before modifying packaging configuration:

1. Identify the affected artifact and its consumers.
2. Read the current repository contract and relevant build rules.
3. Determine whether the file is source, generated output, documentation, template, or local workflow configuration.
4. Confirm the intended inclusion or exclusion.
5. Make the smallest justified change.
6. Rebuild the affected artifact.
7. Inspect the actual contents and run relevant integrity checks.

Avoid broad packaging changes that affect unrelated artifacts.

## 8. Troubleshooting

### Missing Files

Check the artifact's inclusion rules, build configuration, source paths, and build output before changing the source tree.

### Unexpected Files

Check exclusion rules and generated-file handling. Determine whether the files are required metadata, intentional content, or internal-only material.

### Manifest or Hash Mismatch

Rebuild from the intended source and inspect the generated artifact. Verify the manifest-generation process before updating recorded values.

### Different Artifact Contents

Different artifacts may intentionally contain different files. Compare each artifact against its own contract rather than assuming their contents must be identical.

## 9. Validation Checklist

- [ ] The target artifact and its purpose are identified.
- [ ] The current packaging contract has been reviewed.
- [ ] The documented build command has been executed.
- [ ] Expected files are present.
- [ ] Excluded files are absent where required.
- [ ] Applicable manifest and integrity checks have passed.
- [ ] Generated outputs are not being treated as canonical source.
- [ ] Any failures or unverified assumptions are documented.

## Definition of Done

A distribution change is ready for review when the intended artifact has been built, its contents have been inspected, applicable validation checks have been verified, and the change preserves the repository's packaging contracts.

## Related Documentation

- `docs/engineering/repo-contract.md`
- `docs/engineering/knowledge-architecture.md`
- `docs/engineering/library-vs-framework.md`
- `SOULMAP.md`
- `README.md`