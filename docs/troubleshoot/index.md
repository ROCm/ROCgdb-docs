---
myst:
  html_meta:
    "description lang=en": "Find the ROCgdb checks that match what you see in a HIP application: a kernel breakpoint that never stops, wrong output values, or a GPU that ROCgdb doesn't list."
    "keywords": "ROCgdb troubleshooting, debugging problems, kernel breakpoint, HIP debugging"
---

(rocgdb-troubleshoot)=

# Troubleshoot ROCgdb problems

Find the ROCgdb checks that match what you see: a kernel breakpoint that never stops, wrong output values, or a GPU that ROCgdb doesn't list.

## Kernel breakpoint problems

If a kernel breakpoint never stops, or stops somewhere you don't expect, start here.

### The breakpoint is set but never stops

The application runs to completion without stopping at your breakpoint. Work through these checks in order:

1. {ref}`Confirm the build has debug information <rocgdb-bp-check-build>`
2. {ref}`Check that the breakpoint exists <rocgdb-bp-check-exists>`
3. {ref}`Confirm the application reaches the kernel launch <rocgdb-bp-check-launch>`
4. {ref}`Check the kernel name and the code object <rocgdb-bp-check-deferred>`
5. {ref}`Check the known limitations <rocgdb-kl-limitations>`

### The breakpoint stops on a different line than you set

ROCgdb stops somewhere other than the line you set. Start with these checks:

1. {ref}`Check that the breakpoint exists <rocgdb-bp-check-exists>`
2. {ref}`Confirm the build has debug information <rocgdb-bp-check-build>`

### The program exits before the kernel runs

The application ends before it reaches your kernel. Start with these checks:

1. {ref}`Confirm the application reaches the kernel launch <rocgdb-bp-check-launch>`
2. {ref}`Check that ROCgdb can see your GPU <rocgdb-kl-check-gpu>`
3. {ref}`Read the startup warnings <rocgdb-kl-warnings>`

For all the steps and the evidence to include in an issue, see {ref}`rocgdb-troubleshoot-breakpoint-not-hit`.

## Wrong results

If the application runs but its output is wrong, start here.

### The kernel runs but some output values are wrong

The application runs to completion, but some output elements aren't what you expect, or a value you print in ROCgdb looks wrong. Work through these steps in order:

1. {ref}`Rule out HIP API errors <rocgdb-wr-check-hiperr>`
2. {ref}`Work out which work-item wrote the wrong element <rocgdb-wr-find-workitem>`
3. {ref}`Stop only that work-item <rocgdb-wr-stop-workitem>`
4. {ref}`Check the values this work-item reads <rocgdb-wr-check-inputs>`
5. {ref}`Step through and print the value <rocgdb-wr-step-print>`
6. {ref}`Find what overwrites the output <rocgdb-wr-watch>`

For the evidence to include in an issue, see {ref}`rocgdb-troubleshoot-wrong-results`.

## GPU and setup problems

If ROCgdb can't debug your GPU, start here.

### ROCgdb doesn't list your GPU or prints an `amd-dbgapi` or `AMD GPU` warning

ROCgdb can't see your GPU, or it prints a warning about the driver, firmware, or runtime. Start with these checks:

1. {ref}`Check that ROCgdb can see your GPU <rocgdb-kl-check-gpu>`
2. {ref}`Read the startup warnings <rocgdb-kl-warnings>`

## All troubleshooting pages

* {ref}`rocgdb-troubleshoot-breakpoint-not-hit`: Your kernel breakpoint never stops, stops on the wrong line, or the application exits before the kernel runs.
* {ref}`rocgdb-troubleshoot-wrong-results`: Your kernel runs to completion but some output values are wrong, or a value you print isn't what you expect.
* {ref}`rocgdb-known-limitations`: ROCgdb doesn't see your GPU, prints a warning that mentions `amd-dbgapi` or `AMD GPU`, or a feature doesn't work the way it does in CPU code.

If your problem isn't listed, check whether it's a {ref}`known limitation <rocgdb-kl-limitations>`. If no row matches, follow {ref}`Report a problem <rocgdb-kl-report>` to choose where to send it and what evidence to include.
