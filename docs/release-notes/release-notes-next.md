# Next release

## Improvements

* [Clarify the `--bitcoin.*` connection options](https://github.com/lightninglabs/faraday/pull/266).
  The flag descriptions and README now say that `--bitcoin.host` needs the RPC
  port and that the chain backend is only contacted when an endpoint needs it.
  Faraday logs a warning on startup if `--bitcoin.host` has no port.
