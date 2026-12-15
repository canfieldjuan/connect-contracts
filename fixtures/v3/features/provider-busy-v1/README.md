# Busy v3 job submission

Use `golden.json` for the busy job submission check in ADR-0010. Occupy
the admission lane and submit a different valid job. Compare the request
method and path and the response status with the vector. Only `body` is
the response envelope. Validate it against `schemas/v3/error.schema.json`
and compare the error code and retry flag. The message is illustrative.

Verify that the refused job was never admitted. After capacity returns,
submit the unchanged request to the same instance with the same job ID
and verify exactly one admission. The offline vector checks the exchange
format. The provider test must establish the admission behavior.
