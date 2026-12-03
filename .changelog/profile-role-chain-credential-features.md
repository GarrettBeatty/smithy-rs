---
applies_to: ["aws-sdk-rust"]
authors: ["GarrettBeatty"]
references: []
breaking: false
new_feature: false
bug_fix: true
---
Credentials from a role that a profile assumes with `role_arn` now keep the credential feature IDs of the credentials used to assume it, and add `CREDENTIALS_STS_ASSUME_ROLE`, plus `CREDENTIALS_PROFILE_SOURCE_PROFILE` when those credentials come from a `source_profile`. Before, the user agent of a request signed with them only had `CREDENTIALS_PROFILE`.
