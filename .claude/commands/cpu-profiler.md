# CPU Profiler Command

**ANT-ONLY: This command is only available for Anthropic internal builds.**

Action: $ARGUMENTS

---

You are being asked to $ARGUMENTS the CPU profiler. This is an internal debugging tool for profiling Claude Code sessions.

## Implementation

Use the following code to manage the CPU profiler. This module keeps a promise at module scope to control profiling:

```typescript
import { profile } from "bun:jsc";

let defer: ReturnType<typeof Promise.withResolvers> | undefined;

function start() {
  if (defer) {
    stop();
  }
  defer = Promise.withResolvers();
  profile(async function () {
    await defer!.promise;
  }).then(async (result) => {
    await Bun.write("jscprofile.json", JSON.stringify(result));
    console.error("Saved profile to jscprofile.json");
  });
  console.error("CPU profiler started");
}

function stop() {
  if (defer) {
    defer.resolve(undefined);
    console.error("CPU profiler stopped");
  }
  defer = undefined;
}

// Handle the command
const action = "$ARGUMENTS".trim().toLowerCase();
if (action === "start") {
  start();
} else if (action === "stop") {
  stop();
} else {
  console.error("Usage: /cpu-profiler start | stop");
}
```

## Instructions

If the action is **start**:
- Initialize the profiler using the `start()` function above
- The profiler will begin capturing CPU profiling data
- Tell the user that profiling has started

If the action is **stop**:
- Call the `stop()` function to resolve the promise and end profiling
- The profile will be saved to `jscprofile.json` in the current directory
- Tell the user that profiling has stopped and where to find the output file

## Output

The profiler saves its output to `jscprofile.json` which can be loaded into Chrome DevTools or other profiling visualization tools.
