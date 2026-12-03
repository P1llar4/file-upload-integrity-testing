# Repeatable API test procedure

The implementation and its test script are maintained in [secure-file-upload-api](https://github.com/P1llar4/secure-file-upload-api). This repository documents the historical test outcome rather than duplicating the implementation.

1. Clone the implementation repository and follow its README to start the service in a disposable test environment (Docker Compose or native Node.js with PostgreSQL).
2. From a Bash shell in that repository, run `bash scripts/smoke-test.sh http://localhost:3000` against the local test service. Do not use a live customer service or real customer data.
3. Review HTTP status checks, upload/download results and SHA-256 comparisons. Save the actual output from your new run, with endpoint credentials and identifiers removed.

The historical excerpt is not a new test run. No fresh API test was executed when this package was prepared.
