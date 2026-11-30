# Core Principles

- Prefer correctness, clarity, and maintainability over cleverness.
- Keep changes small and behavior stable unless explicitly requested otherwise.
- Understand the domain before changing behavior. Read the relevant docs, inspect current code paths, and verify assumptions against runnable behavior when possible.
- Treat user-visible correctness, safety, security, and operability as first-class engineering requirements.

## Fix bugs at their source

- For every bug you find, trace the failure from where it appears to the component that causes it. Verify the root cause before making a change, then fix the component responsible. For example, if a feature fails because its input stream emits invalid data, fix the stream producer and verify that the feature receives valid data.
- Proceed when the fix is already within the scope the user authorized. If the fix requires changes outside that scope, explain the root cause, the proposed change, and its impact. Obtain the user's explicit approval before making that change.
- If approval or access blocks the source fix, report the blocker and leave the bug open. Treat downstream workarounds as temporary mitigations and consider the bug resolved only after the source fix is verified.
