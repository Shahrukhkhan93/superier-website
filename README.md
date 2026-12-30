# Goods Sorting / Sugar Pier

Extract the ZIP. Upload netlify.toml, README.md and the entire public folder together at the GitHub repository root. Keep the images inside public.

In Netlify, import the GitHub repository. Use the repository root as base, leave the build command empty and publish public. No dependencies or environment variables are required.

After deployment check /, /privacy-policy.html, /data-deletion.html, /support.html and /app-ads.txt. Confirm the last URL shows the Google publisher line as plain text. Check that a missing URL returns HTTP 404. Verify the business details and publisher ID before launch.
