# Next release

## Improvements

* [Add a `--lnd.systemcert` option](https://github.com/lightninglabs/faraday/pull/263)
  that verifies lnd's TLS certificate against the system's trusted
  certificate authorities instead of a certificate file. It can't be combined
  with `--lnd.tlscertpath`.
