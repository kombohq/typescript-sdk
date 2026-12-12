# PostPortalCreateLinkPositiveResponseData

## Example Usage

```typescript
import { PostPortalCreateLinkPositiveResponseData } from "@kombo-api/sdk/models";

let value: PostPortalCreateLinkPositiveResponseData = {
  link: "https://profuse-role.biz",
  expires_at: new Date("2025-07-22T17:53:27.346Z"),
};
```

## Fields

| Field                                                                                                                                                                                        | Type                                                                                                                                                                                         | Required                                                                                                                                                                                     | Description                                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `link`                                                                                                                                                                                       | *string*                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                           | The portal URL to open in a new tab.                                                                                                                                                         |
| `expires_at`                                                                                                                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                                | :heavy_check_mark:                                                                                                                                                                           | The link must be opened before this time. Once opened, it stays usable for two hours.<br/><br/>[](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString) |