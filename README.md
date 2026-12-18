# which

Like the unix `which` utility.

Finds the first instance of a specified executable in the PATH
environment variable.  Does not cache the results, so `hash -r` is not
needed when the PATH changes.

## USAGE

In an ES module (for example, `example.mjs`):

```javascript
import { dirname } from 'node:path'
import which from 'which'

// Rejects if node is not found.
const resolved = await which('node')

// Returns null instead of rejecting if the executable is not found.
const resolvedOrNull = await which('missing-command', { nothrow: true })

// The synchronous API throws if node is not found.
const resolvedSync = which.sync('node')
const resolvedSyncOrNull = which.sync('missing-command', { nothrow: true })

// Override PATH and, on Windows, PATHEXT for a single lookup.
const nodePath = await which('node', {
  path: dirname(process.execPath),
  pathExt: '.EXE',
})
```

In CommonJS, use `const which = require('which')` and place `await` inside an async function.

## CLI USAGE

Just like the BSD `which(1)` binary but using `node-which`.

```
usage: node-which [-as] program ...
```

You can learn more about why the binary is `node-which` and not `which` 
[here](https://github.com/npm/node-which/pull/67)

## OPTIONS

You may pass an options object as the second argument.

- `path`: Use instead of the `PATH` environment variable.
- `pathExt`: Use instead of the `PATHEXT` environment variable.
- `all`: Return all matches, instead of just the first one.  Note that
  this means the function returns an array of strings instead of a
  single string.
