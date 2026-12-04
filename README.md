<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: 2025 The Linux Foundation
-->

# 🏷️ Check Semantic Versioning String/Tag

> [!WARNING]
> **Deprecated.** This action gets no further changes or releases.
> The maintainers plan to archive this repository, and references to
> its existing tags and commits keep working after that.
> [`lfreleng-actions/tag-validate-action`][tag-validate-action]
> replaces it; see
> [Migrating to tag-validate-action](#migrating-to-tag-validate-action).

Validates a given string for conformity to Semantic Versioning.

Refer to the site/documentation: [Semantic Versioning](https://semver.org/)

## tag-validate-semantic-action

## Usage Example

Pass the string to check as input to the action:

```yaml
steps:
  - name: "Check string for: SemVer"
    if: startsWith(github.ref, 'refs/tags/')
    uses: lfreleng-actions/tag-validate-semantic-action@main
    with:
      string: ${{ github.ref_name }}
```

## Inputs

<!-- markdownlint-disable MD013 -->

| Name          | Required | Default   | Description                                     |
| ------------- | -------- | --------- | ----------------------------------------------- |
| string        | True     | N/A       | Tag/version string to check for conformity      |
| exit_on_fail  | False    | false     | Exits/aborts with error if check fails          |

<!-- markdownlint-enable MD013 -->

## Outputs

<!-- markdownlint-disable MD013 -->

| Name        | Description                                                |
| ----------- | ---------------------------------------------------------- |
| valid       | Set true when tag/string conforms to Semantic Versioning   |
| dev_version | Set true when tag contains pre-release/development strings |

<!-- markdownlint-enable MD013 -->

## Migrating to tag-validate-action

Replace the step in the usage example above with a step that calls
[`lfreleng-actions/tag-validate-action`][tag-validate-action]. Pin it to
the commit SHA of a published release, and put that release's tag in
the comment:

<!-- markdownlint-disable MD013 -->

```yaml
steps:
  - name: "Check string for: SemVer"
    if: startsWith(github.ref, 'refs/tags/')
    uses: lfreleng-actions/tag-validate-action@0000000000000000000000000000000000000000  # REPLACE: vX.Y.Z
    with:
      tag_string: ${{ github.ref_name }}
      require_type: 'semver'
```

<!-- markdownlint-enable MD013 -->

### Input mapping

<!-- markdownlint-disable MD013 -->

| This action                           | tag-validate-action                                               |
| ------------------------------------- | ----------------------------------------------------------------- |
| `string`                              | `tag_string`                                                      |
| `exit_on_fail: 'true'`                | `require_type: 'semver'`: a tag that is not SemVer fails the step |
| `exit_on_fail: 'false'` (the default) | No counterpart; see the differences below                         |

<!-- markdownlint-enable MD013 -->

### Output mapping

<!-- markdownlint-disable MD013 -->

| This action   | tag-validate-action                                                        |
| ------------- | -------------------------------------------------------------------------- |
| `valid`       | `valid` with `require_type: 'semver'`; or `tag_type` is `semver` or `both` |
| `dev_version` | `development_tag`                                                          |

<!-- markdownlint-enable MD013 -->

### Differences

1. **A failed check fails the step.** This action sets `valid` to
   `false` and carries on unless `exit_on_fail` is `'true'`. The
   replacement fails the step when the tag does not meet
   `require_type`. To carry on, either set `continue-on-error: true` on
   the step and read `valid`, or omit `require_type` and test whether
   `tag_type` is `semver` or `both`. Without `require_type`, `valid` is
   `true` for any format.
2. **It does more by default.** It uploads its result as a JSON
   artifact (`upload_json`, default `true`). To turn that off, set
   `upload_json` to `false`. Its `github_step_summary` input applies
   to tag verification alone: the `tag_string` step above writes no
   job summary. Keep `upload_json` at `true` when the step reads
   `tag_type` or `development_tag`: with `tag_string`, turning uploads
   off leaves those outputs at `unknown` and `false`, which breaks the
   `tag_type` test above and the `dev_version` mapping.
3. **It takes longer to run.** Each run sets up Python and uv and
   installs the `tag-validate` package from the action's own pinned
   checkout, where this action runs a single bash step.
4. **An uppercase `V` prefix.** This action accepts `V1.2.3`.
   `tag-validate-action` v1.2.0 and earlier classify it as `other`;
   [lfreleng-actions/tag-validate-action#486][tva-486] fixes that.
   Callers with `V`-prefixed tags should move to a release that
   includes the fix.
5. **Development markers differ.** `development_tag` uses the
   replacement's own list of markers, which also counts `test`.

The replacement can also check tag signatures, signing-key ownership,
the branch, tag age and version increments; its
[README][tag-validate-action] documents those inputs.

## Implementation Details

For further details: <https://regex101.com/r/vkijKf/1/>

The RegEx used for semantic compliance is:

`pattern="^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)(?:-((?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*)(?:\.(?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*))*))?(?:\+([0-9a-zA-Z-]+(?:\.[0-9a-zA-Z-]+)*))?$"`

The first RegEx runs as `LC_ALL=C grep -P`, a case-sensitive match in the C
locale, so identifiers must use ASCII letters, as SemVer requires.

The RegEx used for development compliance is:

`pattern="(dev|pre|alpha|beta|rc|snapshot|nightly|canary|preview)"`

For further details: <https://regex101.com/r/d6KWNO/1>

The second RegEx uses the grep flags `"-Eqi"` which makes the match
case-insensitive and allows for partial matches.

[tag-validate-action]: https://github.com/lfreleng-actions/tag-validate-action
[tva-486]: https://github.com/lfreleng-actions/tag-validate-action/issues/486
