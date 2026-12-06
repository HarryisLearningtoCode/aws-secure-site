\# aws-secure-site



A small static website on AWS, built with Terraform, where the files are never public. They sit in a private S3 bucket and are only reachable through CloudFront over HTTPS.



\## What it builds



\- A private S3 bucket (eu-north-1) with all four Block Public Access settings on

\- A CloudFront distribution that redirects HTTP to HTTPS

\- Origin Access Control (OAC), so CloudFront signs its requests to S3

\- A bucket policy that lets only this one CloudFront distribution read the files

\- A simple index.html uploaded by Terraform

\- Resource tags (project = secure-site, owner = harry)



\## How it works



Visitors go to the CloudFront address. CloudFront fetches index.html from the bucket using OAC. If someone tries the bucket address directly, S3 returns Access Denied. That is the point: one front door, bucket stays closed.



\## Run it



1\. Sign in: aws login --profile harry-tf

2\. terraform init

3\. terraform plan

4\. terraform apply

5\. Open the site\_url output in a browser (CloudFront can take a few minutes to deploy)

6\. Delete everything when done: terraform destroy



\## What I checked



\- The CloudFront address shows the page over HTTPS

\- The direct S3 address returns Access Denied



\## Gotcha



I use aws login for credentials, which needs AWS provider 6.23 or newer. On an older provider, Terraform failed with "no valid credential sources". Pinning the provider to \~> 6.23 fixed it.



\## Cost



Small, within free tier for light use.

