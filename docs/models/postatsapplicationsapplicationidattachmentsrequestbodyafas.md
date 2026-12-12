# PostAtsApplicationsApplicationIdAttachmentsRequestBodyAfas

Fields specific to AFAS.

## Example Usage

```typescript
import { PostAtsApplicationsApplicationIdAttachmentsRequestBodyAfas } from "@kombo-api/sdk/models";

let value: PostAtsApplicationsApplicationIdAttachmentsRequestBodyAfas = {};
```

## Fields

| Field                                                                                                                                        | Type                                                                                                                                         | Required                                                                                                                                     | Description                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `fields`                                                                                                                                     | Record<string, *any*>                                                                                                                        | :heavy_minus_sign:                                                                                                                           | Additional fields that we will pass through to the AFAS `KnSubject` `Fields` object. `StId` is set per connection and cannot be passed here. |