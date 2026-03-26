# Prompt Library — Debugging & Diagnosis

Prompts for diagnosing and fixing problems.

---

## Understand an Error

```
I'm getting this error:
[PASTE ERROR + STACK TRACE]

The relevant file is [FILE PATH].
Read that file and explain what's causing the error and how to fix it.
Do not change anything yet — explain first.
```

---

## Runtime Behavior is Wrong

```
[COMPONENT/SERVICE] is doing [WRONG THING] instead of [EXPECTED THING].
Here's what I expect: [DESCRIBE EXPECTATION].
Read [RELEVANT FILES] and identify the root cause.
Propose the minimal fix. Show me the diff before applying.
```

---

## Build Fails

```
`dotnet build` is failing with these errors:
[PASTE ERRORS]

Read the affected files and fix the errors.
Do not refactor anything beyond what's needed to fix the build.
```

---

## Performance Investigation

```
[COMPONENT] feels slow.
Possible causes: unnecessary re-renders, blocking calls in render path, large collections not virtualized.
Read the component and identify performance issues. Prioritize by impact.
```

---

## Test is Failing

```
This bUnit test is failing:
[PASTE TEST + ERROR]

Read the test and the component under test.
Explain why the test fails. Propose whether to fix the component or the test (and why).
```

---

## Mystery State Bug

```
The state of [VARIABLE/COMPONENT] is [UNEXPECTED VALUE] at [POINT IN LIFECYCLE].
I expect it to be [EXPECTED VALUE] because [YOUR REASONING].
Trace the state through the code and find where it diverges from expectation.
```
