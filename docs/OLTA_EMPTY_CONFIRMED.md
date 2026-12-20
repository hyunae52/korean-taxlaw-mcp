# OLTA confirmed zero backport

TaxLab `2.1.0.post3` retains the `2.1.0.post2` runtime, NTS search-proof contract
and locked dependencies. It backports the optional `error.detail.emptyConfirmed`
signal from upstream PR https://github.com/zisu17/korean-taxlaw-mcp/pull/27
(commit `848036d5d5950cfb2b8973e3c763d5c99298f50e`).

The prerequisite upstream total-count checks are included: missing counts,
positive counts without rows, and zero counts with rows are parsing errors.
Both local list tools mark only a first-page search where every requested source
explicitly reports zero and every supplied tax type was recognized. Exact lookup,
subsequent pages and partial failures do not receive the marker. The marker says
nothing about sources outside that call or completion of legal research.

This is a narrow backport, not the entire upstream 2.1.5 release. The upstream
PR's offline MCP-boundary regression cases are retained; the older runtime does
not expose the upstream page-overflow diagnostic `detail.total`, so that test
asserts its existing NOT_FOUND envelope and absence of confirmation instead.
