AD Table:---
ADRoleID | TimeStamp  |	 ADRoleName  |	JobFlowID

UserState Table:--

ADRoleId | UserID  | JobFlowId | TimeStamp

Cluster Table:(Cluster name can probably be the same as cluster id):---

JobFlowId  |  TimeStamp |  CFT Name | Cluster Name |  Application List | IAM EC2 Role ID

Cluster To AD Role Relation Table:---

JobFlowId  |  TimeStampAtTimeOfClusterStartup |	AD Role ID

IAM Role to IAM Perms Table:---

IAM Role ID  |	IAM Policy  | Name | JobFlowId  |  IsInlinePolicy  |  IamPolicyBody  |	TimeStamp

S3 Bucket to To Bucket Meta Data:---

S3BucketName  |	TimeStamp  |  BucketPolicyBody

