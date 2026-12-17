# Working on Exor

Exor is a general-purpose Rust MCP framework in early design. It will host
reusable capabilities locally or through an orchestrator.

- Read [README.md](./README.md) and [CONTRIBUTORS](./CONTRIBUTORS). Stay within the scope agreed with the maintainer.
- Keep the core independent of concrete services and transports. Connect them through explicit ports and adapters.
- For behavior changes, start with the consumer experience. Show the test failing for the intended reason, then make it pass. Retain the end-to-end check as you decompose the work.
- Work on a separate branch and open a draft pull request against `main`. Report what you verified and what remains untested.
- Keep agent and model attribution out of commits, pull requests and other GitHub contributions, including co-author trailers and generation notices.
