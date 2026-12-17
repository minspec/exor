# Exor

Exor is a general-purpose Rust framework for building [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers from reusable capabilities.

**Status — early design.** There is no installable release yet. Contributions are currently by invitation only.

## How Exor will work

A **capability** is a package of services and the configuration that connects them. Each package declares what it provides, what it needs and what effects its operations can have. The goal is to let projects combine capabilities and replace their implementations independently.

A project owner will be able to configure shared services for the system and decide which operations each session may use. Those limits must hold when one capability calls another.

For example, two sessions could share a code index. Both could find a method and inspect its callers. Only the session with permission to edit could change the method, even through a higher-level refactoring tool.

## Running locally or with an orchestrator

Exor is designed to run as a standalone local MCP server or provide operations to an orchestrator such as [Xorchestrate](https://github.com/minspec/xorchestrate). In a managed session, the orchestrator assigns work and evaluates the result. Exor enforces the scope of each operation and reports what happened.

## Development

Experience tests will describe what consumers can accomplish. Architecture tests will protect the boundaries that let capabilities evolve independently.

See [CONTRIBUTORS](./CONTRIBUTORS) for the current participation policy.
