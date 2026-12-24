# Therapy WOW: Netlify drag-and-drop deploy

Everything the site needs is in this folder: the page, the data, the two
functions that save uploads and targets, and the one library they use
(node_modules/@netlify/blobs). There is no build step.

## Deploy (about 2 minutes)

1. Unzip TherapyWOW_Netlify.zip. You get a folder whose top level holds
   index.html, data, netlify, node_modules, netlify.toml and package.json.
2. In Netlify, open the site, then Deploys.
   - If you see a box that says "drag and drop your site output folder here",
     drag the unzipped folder onto it.
   - If there is no drop box (the site is linked to GitHub), use
     Add new site > Deploy manually on the Sites page and drag the folder there
     instead. A new site starts with no saved uploads or targets: re-upload the
     latest SLDR and re-enter targets once.
3. When it says Published, open the site and hard reload (Cmd+Shift+R).

## Check it worked

- The badge at the top says Shared, and the line next to it lists weeks.
- https://<site>/api/targets shows JSON or the word null (not a 404 page).
- https://<site>/data/budget.json shows text starting with {"years".

Drag the whole folder, never index.html on its own: that replaces the site
without the functions and data.
