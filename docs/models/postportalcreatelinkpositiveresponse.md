# PostPortalCreateLinkPositiveResponse

## Example Usage

```typescript
import { PostPortalCreateLinkPositiveResponse } from "@kombo-api/sdk/models";

let value: PostPortalCreateLinkPositiveResponse = {
  status: "success",
  data: {
    link: "https://every-tinderbox.info",
    expires_at: new Date("2025-03-29T05:56:52.016Z"),
  },
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                 | *"success"*                                                                                              | :heavy_check_mark:                                                                                       | N/A                                                                                                      |
| `data`                                                                                                   | [models.PostPortalCreateLinkPositiveResponseData](../models/postportalcreatelinkpositiveresponsedata.md) | :heavy_check_mark:                                                                                       | N/A                                                                                                      |