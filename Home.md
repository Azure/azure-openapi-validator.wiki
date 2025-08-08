## Usage
From root of azure-rest-api-specs repo:

```
npm i
```

```
npm exec -- autorest \
  --v3 --spectral --azure-validator --semantic-validator=false --model-validator=false \
  --openapi-type=arm --openapi-subtype=arm \
  --use=$(pwd)/node_modules/@microsoft.azure/openapi-validator \
  --tag=package-2021-11-01 \
  specification/widget/resource-manager/Microsoft.Widget/Widget/readme.md
```

## Packages
- https://www.npmjs.com/package/@microsoft.azure/openapi-validator
- https://www.npmjs.com/package/@microsoft.azure/openapi-validator-core
- https://www.npmjs.com/package/@microsoft.azure/openapi-validator-rulesets
