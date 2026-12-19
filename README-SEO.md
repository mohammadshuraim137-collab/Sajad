# Dr. Sajad Hussain Sheikh – website + SEO setup

## 1. Publish on GitHub Pages (best for Google ranking)
1. Create a GitHub repo named exactly `YOUR-USERNAME.github.io` (e.g. `sajadsheikh.github.io`) — this gives the clean root URL `https://YOUR-USERNAME.github.io/`.
2. Upload ALL files in this folder (index.html, the .jpg, robots.txt, sitemap.xml, .nojekyll).
3. Repo Settings → Pages → Source: Deploy from branch → `main` / root.

## 2. Replace the placeholder URL
Find & replace `YOUR-USERNAME.github.io` with your real address in: index.html, robots.txt, sitemap.xml.
(Terminal: `sed -i 's/YOUR-USERNAME.github.io/sajadsheikh.github.io/g' index.html robots.txt sitemap.xml`)

## 3. Google Search Console
1. Go to https://search.google.com/search-console → Add property → "URL prefix" → paste your site URL.
2. Choose "HTML tag" verification, copy the tag, paste it in index.html where the commented `google-site-verification` line is (uncomment it), commit, then click Verify.
3. Sitemaps → submit `sitemap.xml`.
4. URL Inspection → paste your homepage URL → "Request indexing".

## 4. Help the name ranking
- Keep the name "Dr. Sajad Hussain Sheikh" consistent everywhere online.
- Link to the site from any profile you control (Facebook, LinkedIn, Google Business Profile, hospital pages).
- Create a Google Business Profile if you see patients at a clinic.
- Indexing takes days to a few weeks; ranking improves with links and time.
