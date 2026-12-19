# GetAtsPoolsResponse

## Example Usage

```typescript
import { GetAtsPoolsResponse } from "@kombo-api/sdk/models/operations";

let value: GetAtsPoolsResponse = {
  result: {
    status: "success",
    data: {
      next:
        "eyJwYWdlIjoxMiwibm90ZSI6InRoaXMgaXMganVzdCBhbiBleGFtcGxlIGFuZCBub3QgcmVwcmVzZW50YXRpdmUgZm9yIGEgcmVhbCBjdXJzb3IhIn0=",
      results: [
        {
          id: "3KgnCNXAiVRMvAmHzmLqzj4F",
          remote_id: "4002837004",
          name: "Senior Engineering Talent",
          description: "Engineers we want to stay in touch with.",
          remote_created_at: new Date("2022-08-07T14:01:29.196Z"),
          remote_updated_at: new Date("2022-08-07T14:01:29.196Z"),
          changed_at: new Date("2022-08-07T14:01:29.196Z"),
          remote_deleted_at: null,
          questionnaire_id: "DycjSwGXb98XDkkYVtUpNQSY",
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `result`                                                                          | [models.GetAtsPoolsPositiveResponse](../../models/getatspoolspositiveresponse.md) | :heavy_check_mark:                                                                | N/A                                                                               |