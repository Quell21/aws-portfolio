# Project 3 – Secure Static Website (S3 + CloudFront)

🌐 **Live site:** https://[your-distribution-id].cloudfront.net

A static portfolio website hosted in a **private S3 bucket** and delivered globally over **HTTPS** through **Amazon CloudFront**. The bucket can only be read by CloudFront using **Origin Access Control (OAC)**. Visitors cannot bypass CloudFront to reach S3 directly.

---

## Architecture

![Architecture](diagram/s3-cloudfront-architecture.png)

```
User ──HTTPS──> CloudFront (*.cloudfront.net, default certificate, caching)
                    │  Origin Access Control (OAC)
                    ▼
               S3 bucket (private, Block Public Access ON)
```

### Before vs. After
| | Before (Day 5) | After (Day 6) |
|---|---|---|
| Flow | User → **public** S3 website endpoint (HTTP only) | User → CloudFront (HTTPS) → **private** S3 bucket via OAC |
| Bucket access | Public (`Principal: "*"`) | Only my CloudFront distribution |
| Block Public Access | OFF | **ON** |
| Direct S3 access | Possible | **Blocked (403)** |

---

## AWS Services Used
| Service | Purpose |
|---|---|
| **Amazon S3** | Stores the website files (private bucket) |
| **Amazon CloudFront** | HTTPS, global caching, the only path to the bucket |
| **Origin Access Control (OAC)** | Lets only CloudFront read from the bucket |
| **AWS CLI** | Deploys files and clears the cache |

---

## What I Built

### Day 5 – S3 static website
- Created an S3 bucket and enabled static website hosting (`index.html` / `error.html`)
- Added a public-read bucket policy (`s3:GetObject`) and tested the website endpoint
- Practiced S3 features: storage classes, versioning (restoring versions, delete markers), lifecycle rules, default encryption (SSE-S3)
- Deployed files with `aws s3 sync` from PowerShell

### Day 6 – CloudFront with a private bucket
- Created a CloudFront distribution with **Redirect HTTP → HTTPS** (HTTPS uses CloudFront's default `*.cloudfront.net` certificate)
- Used the **S3 bucket (REST) origin with OAC** instead of the public website endpoint
- Replaced the public bucket policy with the **OAC bucket policy** (only my distribution's ARN can read objects)
- Turned **Block Public Access back ON**
- Set the **default root object** to `index.html`

### Day 7 – Portfolio site
- Replaced the test page with my portfolio (`index.html`) and deployed it with `sync` + invalidation

---

## Why It Matters
- **Security:** the bucket is private and can't be reached directly, so CloudFront can't be bypassed
- **HTTPS:** the S3 website endpoint only supports HTTP; CloudFront serves the site over HTTPS
- **Performance:** content is cached at edge locations worldwide
- **Cost:** cached responses mean fewer S3 requests
- **No servers to manage:** cheap, highly available, low maintenance

---

## Deployment

```powershell
# 1. Preview changes (nothing is uploaded or deleted)
aws s3 sync . s3://<bucket-name> --exclude ".git*" --delete --dryrun

# 2. Upload new/changed files and remove deleted ones
aws s3 sync . s3://<bucket-name> --exclude ".git*" --delete

# 3. Clear the CloudFront cache so visitors see the update
aws cloudfront create-invalidation --distribution-id <DISTRIBUTION_ID> --paths "/*" --no-cli-pager
```

| Option | What it does |
|---|---|
| `sync` | Uploads only **new or changed** files (compares size and timestamp) |
| `--delete` | Removes files from the bucket that no longer exist locally |
| `--dryrun` | Shows what would happen without making changes |
| `--exclude ".git*"` | Skips Git files like `.gitkeep` |

---

## Issues & Troubleshooting

### 1. CloudFront URL returned an error after switching to a private bucket
**Problem:** After creating the distribution and locking down the bucket, the site would not load through the CloudFront URL.
**Troubleshooting:**
- Verified the bucket policy allowed only `cloudfront.amazonaws.com` from my distribution's ARN (OAC policy)
- Confirmed Block Public Access was ON so the bucket was only reachable through CloudFront
- Checked the distribution's **General** settings and found the **default root object was empty**

**Fix:** Set the default root object to `index.html`.
**Lesson:** With an S3 REST origin + OAC, S3 website settings (index document) no longer apply. CloudFront needs its own default root object, or requests to `/` return Access Denied.

### 2. `.gitkeep` uploaded to the bucket
**Problem:** `aws s3 sync .` uploaded a `.gitkeep` placeholder file along with the site.
**Fix:** Removed it with `aws s3 rm s3://<bucket-name>/.gitkeep` and now sync with `--exclude ".git*"`.

### 3. Choosing the source folder for `sync`
**Problem:** The example command used `./mysite`, which didn't exist on my machine.
**Fix:** Ran the command from inside the site folder using `.` (current folder). From anywhere else: `aws s3 sync <local-folder-path> s3://<bucket-name>`.

### 4. Updated page not showing on the live site
**Problem:** After syncing a new `index.html`, the site still showed the old version.
**Cause:** CloudFront caches files at edge locations until the TTL expires.
**Fix:** Ran a cache invalidation for `/*`. (Alternatives: versioned file names or a shorter TTL.)

### 5. Distribution ID vs. domain name
**Problem:** Wasn't sure whether the distribution ID was the `.cloudfront.net` address.
**Fix:** The ID is the uppercase value starting with **E** (e.g. `E2QWRUHAPOMQZL`), found in the CloudFront console or with:
`aws cloudfront list-distributions --query "DistributionList.Items[*].[Id,DomainName]" --output table`

### 6. Stuck in the CLI output screen
**Problem:** After running the invalidation command, the terminal showed an `(END)` screen.
**Fix:** Pressed `q` to exit the pager. Disabled it permanently with `aws configure set cli_pager ""` (or add `--no-cli-pager`).

### 7. S3 console recommends Amplify Hosting
**Note:** The S3 static website hosting page now suggests AWS Amplify. I chose S3 + CloudFront on purpose to learn how buckets, policies, and OAC fit together (Amplify uses S3 + CloudFront behind the scenes).

---

## Testing
| Test | Result |
|---|---|
| `https://[your-distribution-id].cloudfront.net` loads with 🔒 | ✅ |
| `http://` redirects to `https://` | ✅ |
| Direct S3 URL returns **403** (bucket is private) | ✅ |

---

## Next Steps
- [ ] Add a custom domain with **Route 53** (Alias A record) and an **ACM certificate in us-east-1**
- [ ] Add a CloudFront custom error response (403 → `/error.html`) for missing pages
- [ ] Automate deployment with GitHub Actions (sync + invalidation on push)

---

## Key Takeaways (SAA-C03)
- **CloudFront + OAC** = private bucket, no way around CloudFront
- With OAC, set CloudFront's **default root object**; S3 website settings don't apply
- Old content after an update = **cache** → invalidate, version file names, or lower the TTL
- **Block Public Access** only stops anonymous/public access, not IAM users in the account
- For a custom domain: **A record + Alias** to CloudFront; certificate must be in **us-east-1**

---

## Screenshots
- [ ] CloudFront distribution settings (origin with OAC, default root object)
- [ ] S3 bucket policy (OAC)
- [ ] Block Public Access ON
- [ ] Live site over HTTPS
- [ ] 403 when accessing the bucket directly
