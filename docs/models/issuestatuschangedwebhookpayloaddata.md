# IssueStatusChangedWebhookPayloadData

## Example Usage

```typescript
import { IssueStatusChangedWebhookPayloadData } from "@kombo-api/sdk/models";

let value: IssueStatusChangedWebhookPayloadData = {
  change: "raised",
  issue: {
    id: "<id>",
    type: "<value>",
    title: "<value>",
    status: "OPEN",
    markdown_message: "<value>",
    first_observed_at: new Date("2027-06-26T10:07:49.110Z"),
    resolved_at: new Date("2026-01-19T14:29:59.888Z"),
  },
  integration: {
    id: "<id>",
    tool: "<value>",
    category: "ASSESSMENT",
    end_user: {
      organization_name: "<value>",
      creator_email: "Mallory1@hotmail.com",
      origin_id: null,
    },
  },
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `change`                                                                   | [models.Change](../models/change.md)                                       | :heavy_check_mark:                                                         | Why this webhook was sent: the issue was raised or resolved.               |
| `issue`                                                                    | [models.Issue](../models/issue.md)                                         | :heavy_check_mark:                                                         | N/A                                                                        |
| `integration`                                                              | [models.Integration](../models/integration.md)                             | :heavy_check_mark:                                                         | The integration this issue belongs to. `null` for environment-wide issues. |