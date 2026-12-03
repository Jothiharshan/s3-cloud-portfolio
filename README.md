# Module 03 — Amazon S3 & Cloud Storage

A responsive static portfolio built with HTML, custom CSS, and Tailwind utility classes for the S3 learning task.

- [Live preview](https://jothiharshan.github.io/s3-cloud-portfolio/)
- [Source code](./index.html)

The preview is hosted with GitHub Pages. To complete the assignment's Amazon S3 objective, deploy the static files to a dedicated S3 bucket in your AWS account.

Tailwind's Play CDN is used to keep this beginner project build-tool-free. It requires an internet connection in the visitor's browser and is intended for demos; for production, compile Tailwind into a local CSS file and upload that file with the site.

## Deploy with the AWS console

1. Create a dedicated S3 bucket with a globally unique name in your chosen AWS region.
2. Upload `index.html` from this folder. This page has no local asset files or build step.
3. In the bucket's **Properties**, enable **Static website hosting** and set the index document to `index.html`.
4. Review the bucket's **Permissions** and public-access settings. If your course requires the S3 website endpoint to be public, allow only public `s3:GetObject` access to the site files in this dedicated bucket. Do not store private files in it or weaken account-wide protections.
5. Open the S3 website endpoint and verify the page loads.

For a production website, prefer a private S3 bucket behind Amazon CloudFront with Origin Access Control. S3 website endpoints are intended here as a learning exercise.

## Topics demonstrated

- Buckets, objects, and storage classes
- S3 access control and least-privilege thinking
- Uploading and organizing website files
- Static website hosting
