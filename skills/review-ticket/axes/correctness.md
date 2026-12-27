# Axis: Correctness

Does the change work, safely, with tests that prove it? Leave ticket coverage and code style to the other reviewers.

Trace each changed path through its callers and callees, and look for:

- **Bugs**: wrong logic, unhandled errors, broken callers, races, partial failure, resource leaks
- **Edge cases**: empty, missing, huge, duplicate or malformed input; retries; existing data
- **Security**: missing authentication or authorization, injection, exposed secrets or personal data, unsafe trust in input
- **Tests**: changed behaviour with no test, and tests that would still pass if the code were broken

For each finding, give a concrete way it fails: this input or state leads to this wrong result. For a test gap, name the breakage it would let through. If you can't construct a failure, mark the finding as unproven.
