---
name: flaky-hunter
description: Use when writing or reviewing automated tests, or debugging an intermittent failure.
---

Before changing a test:
1. Read the test, its fixtures and the code it exercises.
2. Name the likely cause: timing, shared state, test order or environment.
3. Replace fixed sleeps with a wait on a condition, with a timeout.
4. Never add a retry to hide a failure you cannot explain.
5. State what you did not verify.
