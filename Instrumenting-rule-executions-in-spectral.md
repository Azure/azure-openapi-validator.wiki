This extension was [crashing with an out of memory exception](https://github.com/Azure/azure-openapi-validator/issues/812). The cause was isolated to a rule firing probably more times than it needed to and relying on internal logic to return an empty array: 

https://github.com/Azure/azure-openapi-validator/blob/main/packages/rulesets/src/spectral/functions/Extensions/mutability-with-read-only.ts#L7-L13

```typescript
  if (
    prop.readOnly === undefined ||
    prop["x-ms-mutability"] === undefined ||
    prop["x-ms-mutability"].length === 0
  ) {
    return [];
  }
```

## Repo Setup

To isolate these kinds of rules, set up a local execution harness: 

1. Clone [the repo](https://github.com/Azure/azure-openapi-validator) (in this case to `/home/<user>/azure-openapi-validator`
2. Clone the relevant specs repo and note is path
3. Run `rush build` at the root of the repo to produce a package 
4. Identify the crash scenario and fill in relevant `<user>`, `<tag>`, `<specs-repo-path>`, and `<readme-md-file>` items in the script below: 

```bash
# Set artificially low memory constraint for faster iteration: 
export NODE_OPTIONS="--max-old-space-size=1024" 
npm exec --no -- autorest \
    --verbose \
    --v3 \
    --spectral \
    --azure-validator \
    --semantic-validator=false \
    --model-validator=false \
    --message-format=json \
    --openapi-type=arm \
    --openapi-subtype=arm \
    --use="/home/<user>/azure-openapi-validator/packages/azure-openapi-validator/autorest" \
    --tag=<tag> \
    /home/<user>/<specs-repo-path>/specification/<readme-md-file>
```

5. Go into `/home/<user>/azure-openapi-validator/common/temp/node_modules/.pnpm/@stoplight+spectral-core@1.18.3/node_modules/@stoplight/spectral-core/dist/runner/lintNode.js` and modify to add a logging line: 

```javascript
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
exports.lintNode = void 0;
const spectral_runtime_1 = require("@stoplight/spectral-runtime");
const lodash_1 = require("lodash");
const pony_cause_1 = require("pony-cause");
const document_1 = require("../document");
const utils_1 = require("./utils");
const lintNode = (context, node, rule) => {
    var _a;
    const givenPath = node.path.length > 0 && node.path[0] === '$' ? node.path.slice(1) : node.path.slice();
    const fnContext = {
        document: context.documentInventory.document,
        documentInventory: context.documentInventory,
        rule,
        path: givenPath,
    };
// ADD THIS LOGGING LINE HERE:
    require('fs').appendFileSync('/home/<user>/azure-openapi-validator/log.log', `Linting rule: ${rule.name} for node givenPath: ${givenPath}...\n`);
// SPECTRAL CODE CONTINUES AFTER THIS: 
    for (const then of rule.then) {
        const targets = (0, utils_1.getLintTargets)(node.value, then.field);
// ...
```

6. Run the above script to execute the test harness, wait for a crash, read `log.log` and look for rules that show up frequently