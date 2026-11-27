# Greening Burundi Together website

This is a responsive GBTo website starter with a Decap CMS administration interface.

## Important before publishing
- Replace `assets/gbto-logo-placeholder.svg` with the official GBTo logo (keep the same filename, or update the references).
- Upload real GBTo activity photographs to the media library through `/admin/`.
- Check every project description and status. The sample Buterere, agriculture and youth entries are draft-style descriptions, not claims that implementation is complete.
- Replace the sample contact email and social links with official GBTo contact details.
- Update `admin/config.yml` `site_url` and `display_url` after Netlify gives you the live URL.

## Publish using your existing GitHub and Netlify accounts
1. Upload these files to the existing GitHub repository `fusibleiradukunda12-ai/gbto-website`, on branch `main` (replace the old `index.html` and add all folders).
2. In Netlify, open the site connected to that repository and trigger a deploy.
3. In Netlify: Site configuration / Identity (or Integrations, depending on the dashboard) enable Identity if available; then enable Git Gateway.
4. In Identity registration settings, set registration to Invite only. Invite your own email address as the site administrator and accept the invitation.
5. Open `https://YOUR-SITE-NAME.netlify.app/admin/` and sign in. The CMS lets you create/edit projects and activity posts and upload photos.

If the Identity / Git Gateway options are not available in your Netlify account, do not share passwords or tokens. The authentication method will need to be configured for the current Netlify account before the CMS can save changes.

## Files
- `index.html`: public website
- `assets/style.css`: visual design
- `assets/site.js`: loads editable content from JSON files
- `admin/index.html`: private CMS entry point
- `admin/config.yml`: CMS collections and Git Gateway configuration
- `content/`: editable homepage, projects, activities and contact records
