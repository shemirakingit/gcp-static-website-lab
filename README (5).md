# Hosting a Static Website on Google Cloud Storage

A serverless "Hello from the Cloud!" page hosted on Google Cloud Storage. Adapted from Jhante Charles's Azure static website lab.

**Video walkthrough:** https://www.loom.com/share/cc529efb305349dd89ac9f179a4fafeb

## Architecture

Visitor → HTTPS → Cloud Storage bucket → `index.html`

| Azure | Google Cloud |
|---|---|
| Resource group | Project |
| Storage account and `$web` container | Cloud Storage bucket |
| Static website setting | Public read access |

## Steps

1. Create a project and confirm billing is linked.
2. Create a bucket: region `us-east1`, Standard class, Uniform access control. Turn off public access prevention.
3. Create `index.html` and upload it to the bucket.
4. Under **Permissions**, grant `allUsers` the **Storage Object Viewer** role.
5. Open `https://storage.googleapis.com/YOUR-BUCKET/index.html` in a private window.

## Screenshots

### Uploaded object in `us-east1`
![Bucket with index.html uploaded](objects.png)

### Public read access
![allUsers granted Storage Object Viewer, with uniform access control](permissions.png)

### Live site
![Live page loaded in an Incognito window](live-site.png)

## Security note

Everything in this bucket is publicly readable, so it should hold only website files.

## Troubleshooting

- **AccessDenied:** check the `allUsers` role.
- **NoSuchKey:** check that the file name is exactly `index.html`.
- **Cannot add `allUsers`:** public access prevention is on, or an organization policy blocks it.

## Cleanup

Delete the bucket. Shut down the project only if nothing else uses it.

## What I learned

- Code belongs inside the file, not in the file name box. I made that mistake and recreated the file.
- Without a custom domain, the link points directly to `index.html`.

## Next step

Add a custom domain with HTTPS through a load balancer (adds cost).
