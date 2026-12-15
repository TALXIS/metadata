# TALXIS Platform Metadata

The kernel of the TALXIS platform: Dataverse's [solution framework](docs/platform/glossary.md#solutions-and-metadata) as
a C# library, on your own machine.

A Dataverse solution is a set of declarative facts: entities, attributes, forms, views, app modules, security roles,
plug-in steps. The kernel reads the solutions of a [workload](docs/platform/glossary.md#workloads-and-apps) from their
source files, resolves their [solution layers](docs/platform/glossary.md#layers), checks them and writes them back. It
needs no environment, no sign-in and no network. The TALXIS command line, the build SDK and the backend use it.

## Try it

Check a solution from the command line:

```bash
dotnet tool install --global TALXIS.CLI
txc workspace validate src/Solutions.SupportDesk
```

## Documents

- [Design](docs/design/README.md): where the kernel is going, topic by topic, with the rules a review checks.
- [Platform overview](docs/platform/overview.md): the TALXIS repositories and how they work together.
- [Contributing](CONTRIBUTING.md): how to build, test and propose a change.

## License

[MIT](LICENSE)
