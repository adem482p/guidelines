# Fail

- Fail immediately when code deviates from the happy path
- Don't fall back to success-shaped behaviour
- Don't be silent, fail explicitly

Why: to reduce the surface area of bug investigation down to the specifc point of failure.

# Report, don't adapt

On deviation from the happy path:
- Code shouldn't adapt
- Code shouldn't proactively fix or workaround the encountered issues
- Code should report the encountered issue alongside a recommened solution
- Code may provide tools the user can utilize to fix issues

Example:
```
./my_cli stop-daemon
Error: No PID file but socket exists and ping fails. use --force-cleanup to remove stale socket file
```

# Issues are symptoms of deeper problems until proven trivial

- Treat issues as symptoms of deeper system problems until proven otherwise.
- Investigate root causes instead of adding patches that accumulate conditions and state.
- Redesign the system so the correct behavior follows naturally.

An issue may expose a flaw in the larger system. Adding conditions to handle it is an easy first response, but those conditions patch the symptom rather than address the cause. As they accumulate, more state is added to track and manage the patches. Investigate the root cause and redesign the system so the correct behavior follows naturally.

# Don't guard what shouldn't be exposed

instead of making the API available and guarding against incorrect use. don't even expose API that can be used incorrectly.

in cases of phase transitions, generate for each phase the object through which the API is available.

# Reduce state

Given some concern, plan the minimal possible state machine for solving it.
The more state is added, the more suspect the module is.

# Enforce state boundaries (encapsulation)

To avoid combinatorial explosion of possible states. and to make reasoning easy.

# Documentation should be general

Documentation should be written in a manner that avoids becoming stale.

- Don't mention of specific code symbols, or hardcoded values, the user is expected to read code for details
- When there are levels of documentation, details should not be copied to surface up into higher level documentation. the user can dig by themselves into lower level knowledge
