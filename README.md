# Module 03 — Amazon S3 & Cloud Storage

A responsive static portfolio built with HTML, custom CSS, and Tailwind utility classes for the S3 learning task.

- [Live preview](https://jothiharshan.github.io/s3-cloud-portfolio/)
- [Source code](./index.html)

The preview is hosted with GitHub Pages. To complete the assignment's Amazon S3 objective, deploy the static files to a dedicated S3 bucket in your AWS account.

Tailwind is compiled to a local CSS file, so the website does not load Tailwind from a third-party CDN at runtime.

## Deploy with the AWS console

1. Create a dedicated S3 bucket with a globally unique name in your chosen AWS region.
2. Build the CSS with `npm install` followed by `npm run build:css`.
3. Upload `index.html` and the generated `assets/tailwind.css` to the bucket, preserving the `assets` folder.
4. In the bucket's **Properties**, enable **Static website hosting** and set the index document to `index.html`.
5. Review the bucket's **Permissions** and public-access settings. If your course requires the S3 website endpoint to be public, allow only public `s3:GetObject` access to the site files in this dedicated bucket. Do not store private files in it or weaken account-wide protections.
6. Open the S3 website endpoint and verify the page loads.

For a production website, prefer a private S3 bucket behind Amazon CloudFront with Origin Access Control. S3 website endpoints are intended here as a learning exercise.

## Topics demonstrated

- Buckets, objects, and storage classes
- S3 access control and least-privilege thinking
- Uploading and organizing website files
- Static website hosting
