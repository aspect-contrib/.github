# aspect-contrib

Repositories that [Aspect](https://aspect.build) maintains together with outside
contributors:

- **Bazel rule sets**, such as `rules_py`.
- **AXL extensions** for the [Aspect CLI](https://github.com/aspect-build/aspect-cli),
  such as the language-specific BUILD file generators that `aspect generate` runs.

Aspect reviews and releases every repository here, and anyone can contribute to it.

## AXL extensions

AXL is the Aspect CLI's extension language, a dialect of Starlark. An AXL extension adds
tasks to the CLI or plugs into one of its built-in tasks, and a repository pins it in its
`MODULE.aspect`. See the [AXL documentation](https://aspect.build/docs/cli/axl) and the
[task reference](https://aspect.build/docs/cli/tasks).

## Versions

Each repository tags its own releases. You choose which version to pin, so upgrading the
Aspect CLI never changes a rule set or an extension under you. Each repository's README
states what it needs, such as the Aspect CLI or Bazel versions it supports, and how
mature it is.

## Contributing

Issues and pull requests are welcome in each repository. Pull request titles follow
[Conventional Commits](https://www.conventionalcommits.org), which a check enforces.
