# PostAtsCandidatesCandidateIdAttachmentsRequestBodyRemoteFields

Additional fields that we will pass through to specific ATS systems.

## Example Usage

```typescript
import { PostAtsCandidatesCandidateIdAttachmentsRequestBodyRemoteFields } from "@kombo-api/sdk/models";

let value: PostAtsCandidatesCandidateIdAttachmentsRequestBodyRemoteFields = {};
```

## Fields

| Field                                                                                                                                            | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `afas`                                                                                                                                           | [models.PostAtsCandidatesCandidateIdAttachmentsRequestBodyAfas](../models/postatscandidatescandidateidattachmentsrequestbodyafas.md)             | :heavy_minus_sign:                                                                                                                               | Fields specific to AFAS.                                                                                                                         |
| `greenhouse`                                                                                                                                     | [models.PostAtsCandidatesCandidateIdAttachmentsRequestBodyGreenhouse](../models/postatscandidatescandidateidattachmentsrequestbodygreenhouse.md) | :heavy_minus_sign:                                                                                                                               | Fields specific to Greenhouse.                                                                                                                   |
| `workable`                                                                                                                                       | [models.PostAtsCandidatesCandidateIdAttachmentsRequestBodyWorkable](../models/postatscandidatescandidateidattachmentsrequestbodyworkable.md)     | :heavy_minus_sign:                                                                                                                               | Workable specific remote fields for ATS actions.                                                                                                 |