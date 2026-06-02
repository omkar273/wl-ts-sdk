<!-- Start SDK Example Usage [usage] -->
```typescript
import { Omkar } from "@omkar273/sdk";

const omkar = new Omkar({
  apiKeyAuth: "<YOUR_API_KEY_HERE>",
});

async function run() {
  const result = await omkar.addons.createAddon({
    lookupKey: "<value>",
    name: "<value>",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->