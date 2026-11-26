# Imported static site

The user requested a public link while keeping `index.html` unchanged.

## Preview

Run the **Preview imported page** workflow. It copies `index.html` to `public/`
and serves that directory on port 5000 using Python's development HTTP server.
There are no application dependencies or required secrets.

## Publishing

Use Static publishing. The build command copies only `index.html` into `public/`,
which is the deployment's public directory. Click Publish in Replit to create
the public URL; configuring publishing does not publish automatically.

## Known behavior preserved intentionally

The imported HTML has no visible page content and attempts a redirect to
`www.google.com` plus the URL fragment. Because the destination has no URL
scheme, browsers treat it as a local path. A blank page or missing-page error
is expected. The user explicitly asked to keep the file unchanged.
