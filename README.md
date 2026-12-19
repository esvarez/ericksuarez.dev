# ericksuarez.dev

Personal blog built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, hosted on AWS (S3 + CloudFront + ACM + Route 53) and deployed by GitHub Actions.

## Run it locally

```sh
git clone --recurse-submodules https://github.com/esvarez/ericksuarez.dev
cd ericksuarez.dev
hugo server            # http://localhost:1313
hugo --minify          # production build in public/
```

Use Hugo **0.172.4** (the version pinned in `.github/workflows/deploy.yml`). PaperMod is a git submodule pinned to a commit; if you cloned without `--recurse-submodules`, run `git submodule update --init`.

New post: `hugo new posts/my-post.md`.

## How it is hosted

`infra/site.yml` is one CloudFormation stack, deployed in **us-east-1** (CloudFront only takes ACM certificates from that region). It creates:

- a private S3 bucket for the built site (no public access; CloudFront reads it through Origin Access Control),
- an ACM certificate for `ericksuarez.dev` and `www.ericksuarez.dev`, validated automatically through Route 53,
- a CloudFront distribution with HTTPS only, HTTP/2 and HTTP/3, the managed security headers policy (HSTS included, which a `.dev` site needs anyway because the whole TLD is HSTS-preloaded),
- a CloudFront Function that redirects `ericksuarez.dev` to `https://www.ericksuarez.dev` (as the old Apache `.htaccess` did) and serves Hugo's pretty URLs (`/posts/` → `/posts/index.html`),
- Route 53 `A`/`AAAA` alias records for the apex and `www`,
- an IAM role that only GitHub Actions runs on `master` of this repo can assume (OIDC, no long-lived keys), allowed to upload to the bucket and invalidate the distribution.

`.github/workflows/deploy.yml` builds the site on every push and pull request. On `master` it also uploads `public/` to S3 and invalidates CloudFront, but only once the repository variables below exist, so nothing deploys before AWS is set up.

Why not Amplify Hosting: the site is plain static files, so S3 + CloudFront is the cheapest option, everything lives in this repo as code, and nothing runs a server.

## Migration steps (one time, done by hand)

These need your AWS account, your domain registrar and DigitalOcean, so they are not automated.

### 1. AWS credentials

Use an admin profile on your machine for the one-time stack deploy (`aws configure sso` or `aws configure`). Check it with:

```sh
aws sts get-caller-identity
```

GitHub Actions does **not** use these credentials; it uses the role the stack creates.

### 2. Move DNS to Route 53

The site needs a Route 53 hosted zone that the domain actually uses, because the certificate validates through it.

1. Create the hosted zone:

   ```sh
   aws route53 create-hosted-zone --name ericksuarez.dev --caller-reference "ericksuarez-dev-$(date +%s)"
   ```

   Write down the zone id (`/hostedzone/Z...`) and the four name servers in the output. Then tag the zone so its $0.50/month shows up with the rest of the blog's costs:

   ```sh
   aws route53 change-tags-for-resource --resource-type hostedzone \
     --resource-id Z_YOUR_ZONE_ID --add-tags Key=Project,Value=ericksuarez.dev
   ```

2. **Copy every record that is not the website** from the current DNS (DigitalOcean's Networking → Domains page, or wherever the zone lives today) into the new zone: `MX`, `TXT` (SPF, DKIM, Google/other verifications), any `CNAME` you still use. Skip the `A`/`AAAA`/`CNAME` for `@` and `www`; the stack creates those. If you skip mail records, mail to the domain stops working.

3. At your **registrar**, replace the name servers with the four Route 53 ones. If DNSSEC is on at the registrar, turn it off first (you can enable it again on Route 53 later).

4. Wait until the change is visible:

   ```sh
   dig NS ericksuarez.dev +short
   ```

   It should list the `awsdns` servers. This can take from minutes to the TTL of the old NS records (up to 48 hours).

Until the stack is deployed, the website will not answer on the new DNS, so do steps 2 to 4 close to step 3 below if you want very little downtime. (Copying the old `A` record into the new zone keeps the DigitalOcean site up in the meantime; the stack replaces it.) Note: if you copy that `A` record, delete it before deploying the stack, or CloudFormation will fail because the record already exists.

### 3. Deploy the stack

```sh
aws cloudformation deploy \
  --region us-east-1 \
  --stack-name ericksuarez-dev \
  --template-file infra/site.yml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides HostedZoneId=Z_YOUR_ZONE_ID \
  --tags Project=ericksuarez.dev
```

- The template already tags the bucket, certificate, distribution and deploy role with `Project=ericksuarez.dev`; `--tags` also puts it on the stack and on anything else CloudFormation can tag.

- If your account already has the GitHub OIDC provider (`aws iam list-open-id-connect-providers`), add `CreateGitHubOidcProvider=false`.
- The first deploy waits for the certificate to validate and for CloudFront to roll out; 10 to 30 minutes is normal. If it hangs on the certificate, the name servers from step 2 are not live yet.

Then read the outputs:

```sh
aws cloudformation describe-stacks --region us-east-1 --stack-name ericksuarez-dev \
  --query "Stacks[0].Outputs" --output table
```

### 4. Connect GitHub Actions

In the repo: **Settings → Secrets and variables → Actions → Variables**, add:

| Variable | Value |
| --- | --- |
| `AWS_DEPLOY_ROLE_ARN` | `DeployRoleArn` output |
| `AWS_S3_BUCKET` | `BucketName` output |
| `AWS_CLOUDFRONT_DISTRIBUTION_ID` | `DistributionId` output |
| `AWS_REGION` | `us-east-1` (optional, it is the default) |

Then run the workflow once: **Actions → Build and deploy → Run workflow** on `master` (or merge to `master`). Check:

```sh
curl -sI https://www.ericksuarez.dev | head -n 1   # HTTP/2 200
curl -sI https://ericksuarez.dev | grep -i location # https://www.ericksuarez.dev/
```

### 5. Optional: transfer the registration to Route 53

Since May 2026 Route 53 supports `.dev` domains ([announcement](https://aws.amazon.com/about-aws/whats-new/2026/05/amazon-route-53-domains/)); its [.dev page](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dev.html) lists transfer lock and authorization-code support for transfers. The website does not need this; moving DNS (step 2) is enough. Transferring puts billing and renewal in AWS too. To transfer: unlock the domain and get the authorization code at your current registrar, then use **Route 53 → Registered domains → Transfer in**. A transfer adds one year to the registration and is charged like a renewal. Do it after the site is live on AWS, so a transfer problem cannot take the site down.

### 6. Shut down DigitalOcean

Once `https://www.ericksuarez.dev` is served by CloudFront and the NS change has had a day to settle:

1. Take a snapshot of the droplet if you want a backup, then destroy it (**Droplets → … → Destroy**). Billing for a droplet keeps running while it exists, even powered off.
2. Delete the domain from **Networking → Domains** in DigitalOcean (it no longer answers for it anyway).
3. Remove any DigitalOcean reserved IP, volume or snapshot you no longer want, since those are billed separately.

## Cost

For a small personal blog: the Route 53 hosted zone ($0.50/month), plus S3 and CloudFront usage that usually stays within the free tier or a few cents. ACM public certificates are free.

### See the blog's cost each month

Every billable resource of the blog carries the tag `Project=ericksuarez.dev` (the stack's resources from the template, the hosted zone from step 2). AWS only uses a tag in billing after you activate it, once:

1. After the stack is deployed, open **Billing and Cost Management → Cost allocation tags**. The `Project` key can take up to 24 hours to appear there.
2. Select `Project` under **User-defined cost allocation tags** and choose **Activate**. Or from the CLI: `aws ce update-cost-allocation-tags-status --cost-allocation-tags-status TagKey=Project,Status=Active`.
3. Optional: choose **Backfill tags** on the same page to apply it to past months too (up to 12 months back). Usage from before a resource had the tag stays untagged.
4. In **Cost Explorer**, filter by **Tag → Project → ericksuarez.dev** and set the granularity to **Monthly**. Data refreshes about once a day.

This has to be done from the management account if the AWS account is part of an organization. Sources: [Activating user-defined cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html), [Backfill cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-allocation-backfill.html).
