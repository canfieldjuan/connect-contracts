# V3 metadata conformance fixtures

These synthetic fixtures exercise JSON shape, cross-document metadata semantics
and the transport binding for a busy job submission.
The large OCR descriptor intentionally carries metadata without an artifact body; it is
not proof of a real PDF, download integrity, OCR quality or production behavior.
`index.json` supplies expected validity, selected manifest and original request.
For `valid/error-provider_busy.json`, the index also supplies `method`, `path`
and `http_status`. Compare these with the HTTP exchange and validate the
response body separately. Only the fixture itself goes on the wire.
Runtime streaming/integrity/crash/concurrency proofs remain ADR-0010 implementation gates.
Existing v1/v2 fixture bytes remain unchanged.
