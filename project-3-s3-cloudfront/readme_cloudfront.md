DAY 6 - CLOUDFRONT + ROUTE 53 (PRIVATE S3 ORIGIN)

BEFORE: Domain (Route 53 A record) -> CloudFront -> public S3 website endpoint
AFTER:  Domain (Route 53 Alias A) -> CloudFront (HTTPS) -> private S3 bucket via OAC

- Turned Block Public Access back ON
- Replaced the public bucket policy with an OAC policy (only my CloudFront
  distribution can read objects)
- Visitors can no longer bypass CloudFront to reach the bucket directly
WHY: Security (private bucket), HTTPS, faster global delivery, lower S3 costs

ISSUES:
 
- Unable to access the distribution page after creating. Resolved the issue by troubleshooting the following:
  - ensured that it was only accessible via cloudfront by checking the bucket policy and turning off all external access within s3. Then checked the general information in cloudfront and determined that the default root was not identified. once changed to index.html it resolved the issue.
