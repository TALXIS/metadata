# TALXIS Platform Metadata

The kernel of the TALXIS platform: a C# library that implements Dataverse's
[solution framework](docs/platform/glossary.md#solution-framework).

A Dataverse solution is a set of declarative facts: entities, attributes, forms, views, app modules, security roles,
plug-in steps. The kernel reads the solutions of a [workload](docs/platform/glossary.md#workload) from their source
files, resolves their [solution layers](docs/platform/glossary.md#solution-layer), checks them and writes them back. It
runs offline, without an environment. The TALXIS command line, the build SDK and the backend use it.

## Try it

Check a solution from the command line:

```bash
dotnet tool install --global TALXIS.CLI
txc workspace validate src/Solutions.SupportDesk
```

## Documents

- [Design](docs/design/README.md): where the kernel is going, topic by topic, with the rules a review checks
- [TALXIS repositories](docs/platform/repositories.md): what each repository owns, and the TALXIS runtime
- [Contributing](CONTRIBUTING.md): how to build, test and propose a change
- [All documents](docs/README.md): what each folder holds

## License

[MIT](LICENSE)
