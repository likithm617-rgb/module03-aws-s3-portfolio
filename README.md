# Module 03: Amazon S3 & Cloud Storage

Deployed a static portfolio website on Amazon S3 using minimal client-side HTML and a bucket-policy-driven public-read configuration.

- **Bucket:** `likith-portfolio-s3-2027`
- **Region:** `ap-south-1`
- **Access Control:** ACLs disabled; Block Public Access adjusted for public-read policy + `s3:GetObject` bucket policy
- **Encryption:** SSE-S3
- **Static Website Hosting:** Enabled (`index.html`, `error.html`)
- **Live URL:** http://likith-portfolio-s3-2027.s3-website.ap-south-1.amazonaws.com

## Verification

![Live S3 Portfolio](screenshots/s3-portfolio.png)
