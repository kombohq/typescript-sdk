# GetAtsPoolsPositiveResponseData

## Example Usage

```typescript
import { GetAtsPoolsPositiveResponseData } from "@kombo-api/sdk/models";

let value: GetAtsPoolsPositiveResponseData = {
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
};
```

## Fields

| Field                                                                                                                                   | Type                                                                                                                                    | Required                                                                                                                                | Description                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `next`                                                                                                                                  | *string*                                                                                                                                | :heavy_check_mark:                                                                                                                      | Cursor string that can be passed to the `cursor` query parameter to get the next page. If this is `null`, then there are no more pages. |
| `results`                                                                                                                               | [models.GetAtsPoolsPositiveResponseResult](../models/getatspoolspositiveresponseresult.md)[]                                            | :heavy_check_mark:                                                                                                                      | N/A                                                                                                                                     |