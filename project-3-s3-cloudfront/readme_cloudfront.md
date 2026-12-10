DAY 6 - CLOUDFRONT + ROUTE 53 (PRIVATE S3 ORIGIN)

BEFORE: Domain (Route 53 A record) -> CloudFront -> public S3 website endpoint
AFTER:  Domain (Route 53 Alias A) -> CloudFront (HTTPS) -> private S3 bucket via OAC

- Turned Block Public Access back ON
- Replaced the public bucket policy with an OAC policy (only my CloudFront
  distribution can read objects)
- Visitors can no longer bypass CloudFront to reach the bucket directly
WHY: Security (private bucket), HTTPS, faster global delivery, lower S3 costs
