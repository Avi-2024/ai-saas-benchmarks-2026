# Cloudflare R2 vs AWS S3 Egress Costs in 2026: 10TB Monthly Media Math for SaaS Apps

> Exact 2026 cost breakdown comparing Cloudflare R2 vs AWS S3 across 500GB storage and 10TB monthly egress bandwidth, plus CloudFront vs custom domain traps.

**Full Interactive Guide & Benchmarks:** [https://toolvaluelab.com/cloudflare-r2-vs-aws-s3-egress-cost-calculator-2026/](https://toolvaluelab.com/cloudflare-r2-vs-aws-s3-egress-cost-calculator-2026/)

---

Cloud storage pricing pages look deceptively cheap until real users start downloading videos, PDFs, or product thumbnails. While storing 500 GB of objects on Amazon S3 costs roughly $11.50 per month, serving 10 TB of public egress traffic straight from S3 triggers over **$900 in data-transfer fees**—turning a profitable SaaS side project into an unexpected cloud bill shock.

In 2026, engineering teams overwhelmingly split into two camps: keeping raw S3 for private IAM/AWS-internal pipelines, or shifting public media buckets to **Cloudflare R2** for zero egress billing. Here is the exact math before you choose.

---

## Exact Monthly Bill: 500 GB Stored + 10 TB Public Downloads

| Cost Line Item | AWS S3 Standard (Direct Egress) | AWS S3 + CloudFront CDN (Estimated) | Cloudflare R2 (Public Custom Domain) |
| --- | --- | --- | --- |
| 500 GB Object Storage | ~$11.50 / mo ($0.023/GB) | ~$11.50 / mo | ~$7.35 / mo (first 10 GB free; $0.015/GB) |
| 10 TB Public Egress Traffic | ~$920 / mo ($0.09/GB after 100GB free) | ~$800+ / mo (1TB free tier, then ~$0.085/GB) | $0.00 / mo (Zero egress fees) |
| Class A / B Operations (5M reads) | ~$2.00 – $5.00 | ~$2.00 + CloudFront request fees | $0.00 up to 10M Class B reads/mo |
| Total Estimated Monthly Bill | ~$935 / mo | ~$815 / mo | ~$7.35 – $12 / mo |

## Where AWS S3 Still Beats Cloudflare R2

  
- **Intra-Region EC2 / Lambda / SageMaker 

---

Read the complete up-to-date benchmark and FAQ on **[https://toolvaluelab.com/cloudflare-r2-vs-aws-s3-egress-cost-calculator-2026/](https://toolvaluelab.com/cloudflare-r2-vs-aws-s3-egress-cost-calculator-2026/)**.
