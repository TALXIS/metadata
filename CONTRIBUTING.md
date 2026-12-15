# Contributing

The rules every TALXIS repository shares are in [Contributing across repositories](docs/platform/contributing.md). This
page adds how to build and test the kernel.

Read [docs/design/README.md](docs/design/README.md) first: the design documents are the target the code converges on.
[docs/code-rules.md](docs/code-rules.md) holds the code rules and their checks. What the code still lacks is in
[docs/gaps.md](docs/gaps.md), and the order of work is in [docs/roadmap.md](docs/roadmap.md).

## Build and test

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and Git.

```sh
dotnet build
dotnet test
```

Continuous integration runs both commands on every pull request. Every check runs in them, offline
([CN-11](docs/platform/contributing.md#cn-11)). The build also checks C# type names and documents against the
[glossary](docs/platform/glossary.md) ([code rules](docs/code-rules.md#enforcement)).
