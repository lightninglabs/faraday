# Next release

## Bug Fixes

* [Fix a crash in the audit report when a settled AMP invoice falls in the
  report range](https://github.com/lightninglabs/faraday/pull/267). AMP
  invoices have no invoice-level preimage, so their receipt entries now have
  an empty reference instead of dereferencing a nil preimage.
