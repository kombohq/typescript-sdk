# GetHrisPayrollAssignmentsResponse

## Example Usage

```typescript
import { GetHrisPayrollAssignmentsResponse } from "@kombo-api/sdk/models/operations";
import { RFCDate } from "@kombo-api/sdk/types";

let value: GetHrisPayrollAssignmentsResponse = {
  result: {
    status: "success",
    data: {
      next:
        "eyJwYWdlIjoxMiwibm90ZSI6InRoaXMgaXMganVzdCBhbiBleGFtcGxlIGFuZCBub3QgcmVwcmVzZW50YXRpdmUgZm9yIGEgcmVhbCBjdXJzb3IhIn0=",
      results: [
        {
          id: "3Rr5mVhEoJ4zQJMDfRfkYcFi",
          remote_id: "CT-00042-1",
          employee: {
            id: "8hTq3WnZkR5vLmYc2XsBdPfA",
            remote_id: "1042",
            first_name: "Jane",
            last_name: "Doe",
            display_full_name: "Jane Doe",
            work_email: "jane.doe@acme.com",
            remote_deleted_at: null,
          },
          legal_entity_id: "5JkP9sQwYt3mNcVb8ZrLhGeD",
          start_date: new RFCDate("2024-03-01T00:00:00Z"),
          end_date: null,
          job_title: "Account Executive",
          changed_at: new Date("2026-12-02T10:12:00Z"),
          remote_deleted_at: null,
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                                                         | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `result`                                                                                                      | [models.GetHrisPayrollAssignmentsPositiveResponse](../../models/gethrispayrollassignmentspositiveresponse.md) | :heavy_check_mark:                                                                                            | N/A                                                                                                           |