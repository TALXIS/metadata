# Debugging and tracing

Debugging and tracing show what a workload does while the [local stack](running-the-local-stack.md#the-development-loop)
runs. A trace viewer reads the stack's OpenTelemetry, and a debugger needs the source maps and PDBs of each build.

## How it works

Aspire's dashboard is one viewer of the stack's OpenTelemetry, not an orchestrator ([DBG-1](#dbg-1)).

## Rules

- <a id="dbg-1"></a>DBG-1 DO export OpenTelemetry from the local process only when an endpoint is set, and require no
  viewer. Any viewer then works, Aspire's dashboard included
- <a id="dbg-2"></a>DBG-2 DO keep source maps and PDBs with every output of a build. A debugger otherwise shows the
  bundle or nothing

## Related

- [RUN-8](running-the-local-stack.md#run-8): the commands that print logs and traces without a viewer
- [Building code projects](building-code-projects.md#bcp-1): the build commands whose output a debugger reads
