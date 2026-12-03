# DAY 5 - S3 STATIC WEBSITE 30-Day AWS Project #
## WHAT I BUILT
A static website hosted on Amazon S3. I deployed the site files from my computer to the S3 bucket using the AWS CLI in PowerShell (pwsh):

aws s3 sync . s3://<bucket-name>
Setup steps:

Created an S3 bucket and turned off "Block all public access"
Enabled Static Website Hosting (index.html / error.html)
Added a bucket policy allowing public read (s3:GetObject)
Uploaded and updated the site with "aws s3 sync"
Tested the website endpoint and the custom error page
Also practiced: storage classes, versioning (restoring older versions and delete markers), lifecycle rules, and default encryption (SSE-S3).

## WHY IT MATTERS
S3 can host a website with no servers to manage. It's cheap, highly available, and low maintenance - a good fit for portfolios, documentation, and front-end sites. It's also the base for adding CloudFront (HTTPS/CDN) and Route 53 (custom domain) next.

## WHAT I LEARNED / ISSUES I FIXED
Choosing the source folder for sync

I used "." because my terminal was already inside the website folder.
If I'm not in that folder, I need to give the folder path first, then the bucket: aws s3 sync s3://
Unwanted .gitkeep file uploaded

"sync" uploaded a .gitkeep placeholder file (used by Git to keep empty folders) along with the website files.
Removed it from the bucket: aws s3 rm s3:///.gitkeep
In the future, exclude Git files when syncing: aws s3 sync . s3:// --exclude ".git*"
Amplify Hosting suggestion

The S3 console now recommends AWS Amplify Hosting for static sites.
I chose S3 website hosting on purpose to learn how buckets, bucket policies, and public access work (and because it's covered on the SAA-C03 exam).

## KEY COMMANDS
aws s3 ls                                   # list buckets
aws s3 ls s3://<bucket-name>                # list files in a bucket
aws s3 sync . s3://<bucket-name> --exclude ".git*"
aws s3 rm s3://<bucket-name>/<file>         # delete a file
