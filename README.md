# aws-portfolio

How [zizo.page](https://zizo.page), my portfolio, runs on AWS, behind Cloudflare, without any server to maintain.

<img src="map.svg" alt="Visitors go through Cloudflare, which passes them to CloudFront. CloudFront reads the files from a private S3 bucket and sends /api/ to Lambda, which uses DynamoDB. GitHub Actions publishes each change to S3." width="400">

- **Blue, a visit:** Cloudflare filters the traffic and passes it to CloudFront, which gets the files from S3 and the visit count from Lambda.
- **Green, a change:** I save it on GitHub. GitHub Actions checks it and publishes it.

## Why each piece

| Piece | Why |
|---|---|
| **Cloudflare** | The domain, its DNS and the front door: DDoS protection and rate limiting |
| **S3** | The pages are the same for everyone, so storing files is enough. The bucket is private |
| **CloudFront** | Delivers the files and keeps the bucket private |
| **OAC** | Signs the requests from CloudFront, so S3 and Lambda reject everyone else |
| **Lambda** | Counts visits. It only runs when someone comes in |
| **DynamoDB** | Keeps the number, because Lambda remembers nothing between runs |
| **IAM** | Least privilege: the counter can only write its logs and read and update one table |
| **ACM** | The certificate for HTTPS between Cloudflare and CloudFront. It is in `us-east-1` because CloudFront requires it |
| **GitHub Actions + OIDC** | Publishes with temporary credentials. No AWS keys are stored |

## What I ran into

- AWS creates a Lambda role that is far too open in this type of account, so I made a limited one.
- A private bucket answers 403 for a missing page. CloudFront turns it into a proper 404.
- I once missed a comma. The check stopped the publish and the live site did not change.

## Limits

- The counter does not tell people from bots.

The code was written with Claude, an AI assistant. I chose the design and set up AWS and the domain myself.
