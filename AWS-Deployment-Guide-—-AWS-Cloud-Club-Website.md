# AWS Deployment Guide — AWS Cloud Club Website

## Prerequisites

- AWS account (free tier is sufficient)
- Node.js 18+ installed locally
- AWS CLI installed (optional but recommended)

---

## Step 1 — Build the Project

Run this in the project folder:

```bash
npm install
npm run build
```

This creates a `dist/` folder containing the entire website as static files. This is what you upload to AWS.

```
dist/
├── index.html
├── assets/
│   ├── index-[hash].js
│   ├── index-[hash].css
│   └── scene-[hash].spline
└── ...
```

---

## Option A — AWS Amplify (Recommended for Beginners)

Amplify is the easiest path. No CLI needed — drag and drop in the browser.

### Steps

**1. Open AWS Console**
Go to [console.aws.amazon.com](https://console.aws.amazon.com) and log in.

**2. Go to Amplify**
Search "Amplify" in the search bar → click **AWS Amplify**

**3. Create a new app**
- Click **Create new app**
- Choose **Deploy without Git provider**
- Click **Start manual deployment**

**4. Upload your build**
- App name: `aws-cloud-club`
- Environment name: `production`
- Method: **Drag and drop**
- Drag your entire `dist/` folder into the upload area
- Click **Save and deploy**

**5. Access your site**
Amplify will give you a URL like:
`https://main.d1abcdef.amplifyapp.com`

The site is live within 1–2 minutes.

### Adding a Custom Domain (Optional)

1. In Amplify → your app → **Domain management**
2. Click **Add domain**
3. Enter your domain (e.g. `awscloudclub.com`)
4. Follow the DNS verification steps (Amplify guides you through this)
5. SSL certificate is issued automatically — takes ~15 min

### Re-deploying After Updates

1. Run `npm run build` again
2. Go to Amplify → your app → **Manual deploys**
3. Drag the new `dist/` folder
4. Deploy

---

## Option B — S3 + CloudFront (Proper AWS Architecture)

This is the production-grade approach and great for learning AWS properly.

### Part 1 — Create an S3 Bucket

**1. Go to S3**
AWS Console → S3 → **Create bucket**

**2. Configure the bucket**
- Bucket name: `aws-cloud-club-website` (must be globally unique)
- Region: `ap-southeast-2` (Sydney — closest to Melbourne)
- **Uncheck** "Block all public access"
- Acknowledge the warning checkbox
- Click **Create bucket**

**3. Enable static website hosting**
- Open your bucket → **Properties** tab
- Scroll to **Static website hosting** → Edit
- Enable it
- Index document: `index.html`
- Error document: `index.html` (important for React routing)
- Save

**4. Set bucket policy (allow public read)**
- Go to **Permissions** tab → **Bucket policy** → Edit
- Paste this (replace `YOUR-BUCKET-NAME`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

- Click **Save changes**

**5. Upload your files**
- Go to **Objects** tab → **Upload**
- Click **Add files** and select everything inside `dist/` (not the folder itself — the contents)
- Click **Upload**

Your site is now accessible at the S3 website URL (shown in Properties → Static website hosting). It will look like:
`http://aws-cloud-club-website.s3-website-ap-southeast-2.amazonaws.com`

---

### Part 2 — Create a CloudFront Distribution

CloudFront adds HTTPS, global speed, and caching on top of S3.

**1. Go to CloudFront**
AWS Console → CloudFront → **Create distribution**

**2. Configure origin**
- Origin domain: paste your S3 **website endpoint** URL (from S3 → Properties → Static website hosting)
  - It looks like: `aws-cloud-club-website.s3-website-ap-southeast-2.amazonaws.com`
  - **Important:** Use the website endpoint, NOT the S3 bucket ARN
- Protocol: HTTP only (S3 website endpoints don't support HTTPS directly)

**3. Configure cache behaviour**
- Viewer protocol policy: **Redirect HTTP to HTTPS**
- Cache policy: **CachingOptimized** (recommended)

**4. Configure settings**
- Default root object: `index.html`
- Price class: Use all edge locations (or just Asia/Pacific to save cost)

**5. Add custom error response (critical for React routing)**
- Scroll to **Error pages** → **Create custom error response**
- HTTP error code: `403`
- Response page path: `/index.html`
- HTTP response code: `200`
- Repeat for error code `404`

**6. Create distribution**
- Click **Create distribution**
- Wait ~5–10 minutes for deployment to complete

Your site is now live at: `https://d1abcdefg.cloudfront.net`

---

### Part 3 — Custom Domain with Route 53 (Optional)

**1. Register or transfer your domain**
AWS Console → Route 53 → Register domain (or use an existing registrar)

**2. Request an SSL certificate**
- Go to **AWS Certificate Manager (ACM)**
- Region must be **us-east-1** (required for CloudFront)
- Request a public certificate for your domain
- Validate via DNS (ACM gives you a CNAME record to add)

**3. Add domain to CloudFront**
- CloudFront → your distribution → Edit
- Alternate domain names (CNAMEs): add `yourdomain.com` and `www.yourdomain.com`
- Custom SSL certificate: select the ACM certificate you created

**4. Create DNS records in Route 53**
- Route 53 → your hosted zone → Create record
- Record type: **A**
- Alias: Yes → target = your CloudFront distribution
- Repeat for `www` subdomain

---

## Re-deploying Updates (S3 + CloudFront)

**1. Build**
```bash
npm run build
```

**2. Upload to S3**
Using AWS CLI (fastest):
```bash
aws s3 sync dist/ s3://YOUR-BUCKET-NAME --delete
```

Or manually via the console: delete old files → upload new `dist/` contents.

**3. Invalidate CloudFront cache**
```bash
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```

Or via console: CloudFront → your distribution → Invalidations → Create → enter `/*`

---

## AWS CLI Setup (Optional but Useful)

Install the CLI and configure it once:

```bash
# Install
brew install awscli          # macOS
# or download from aws.amazon.com/cli

# Configure
aws configure
# Enter: Access Key ID, Secret Access Key, Region (ap-southeast-2), Output (json)
```

Get your Access Key: AWS Console → IAM → Users → your user → Security credentials → Create access key

---

## Cost Summary

| Service | Free Tier | Ongoing Cost |
|---|---|---|
| S3 | 5GB storage, 20K GET/month | ~$0.025/GB + $0.0004/10K requests |
| CloudFront | 1TB transfer, 10M requests/month | ~$0.0085/GB after free tier |
| Route 53 | Not free | $0.50/hosted zone/month |
| ACM (SSL) | Free | Free |
| **Total (typical club site)** | **$0 for first 12 months** | **~$1–3/month after** |
