# PostAtsJobsJobIdApplicationsRequestBodyHeyrecruit

Fields specific to Heyrecruit.

## Example Usage

```typescript
import { PostAtsJobsJobIdApplicationsRequestBodyHeyrecruit } from "@kombo-api/sdk/models";

let value: PostAtsJobsJobIdApplicationsRequestBodyHeyrecruit = {};
```

## Fields

| Field                                                                                                                                                     | Type                                                                                                                                                      | Required                                                                                                                                                  | Description                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `applicant`                                                                                                                                               | Record<string, *any*>                                                                                                                                     | :heavy_minus_sign:                                                                                                                                        | Fields that we will pass through to Heyrecruit's `applicant` object on `POST /applicant-jobs/add`.                                                        |
| `analytics`                                                                                                                                               | Record<string, *any*>                                                                                                                                     | :heavy_minus_sign:                                                                                                                                        | Fields that we will pass through to Heyrecruit's top-level `analytics` object on `POST /applicant-jobs/add`. `referrer` takes priority over `utm_source`. |