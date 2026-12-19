# Contributing

Thank you for wanting to help. This guide applies to every repository in this organization that doesn't have a contributing guide of its own. It is the same across the VenusianScrapyard organizations.

## Where a change goes

Some organizations hold only read-only copies of components that are developed elsewhere. Those repositories are written by a release process, so an issue or pull request there won't be seen in the right place. Send it to the source:

| Repositories in | Are developed in |
|---|---|
| [venusian-voyager](https://github.com/venusian-voyager) | [VenusianPHP/framework](https://github.com/VenusianPHP/framework) |
| [venusian-surface](https://github.com/venusian-surface) | [VenusianPHP/topside](https://github.com/VenusianPHP/topside) |
| [venusian-mariner](https://github.com/venusian-mariner) | [VenusianPHP/serve](https://github.com/VenusianPHP/serve) |
| [general-purpose-io](https://github.com/general-purpose-io) | [ScrapyardIO/framework](https://github.com/ScrapyardIO/framework) |
| [superconductor-fabricate](https://github.com/superconductor-fabricate) | [superconductor-mcp/core](https://github.com/superconductor-mcp/core) |

A repository whose description starts with `[READ ONLY]` names its source in that description. Everywhere else, the repository you are looking at is the right place.

## Reporting a bug

Open an issue with:

- The version of the package, your PHP version, and your operating system and CPU
- Which PHP extensions are involved, and how you installed them
- The smallest piece of code that shows the problem, and what you expected to happen
- For hardware: the board, the bus, and how the part is wired

## Pull requests

- Branch from the repository's default branch. In the frameworks that is the release line in development, such as `0.12.x`.
- Keep a pull request to one change, and say what it changes and why.
- Add or update tests for what you changed, and run the repository's test suite before you open it.
- Changes to documentation go to [VenusianPHP/docs](https://github.com/VenusianPHP/docs).

## Security

Please don't report a security problem in a public issue. See the [security policy](SECURITY.md).

## Conduct

Everyone taking part is expected to follow the [code of conduct](CODE_OF_CONDUCT.md).
