HOW TO PUBLISH (GitHub Pages)
1. Put your Gita explorer HTML file in the gita folder and name it index.html.
2. Create a GitHub repo (public) and upload everything in this folder: index.html, gita/, soundarya-lahari/.
3. Repo Settings > Pages > deploy from branch "main", folder "/ (root)".
4. For your own domain: in Pages settings enter the domain, tick Enforce HTTPS, and add the DNS records GitHub shows at your domain registrar.
Later: to add a new verse to Soundarya Lahari, replace soundarya-lahari/index.html with the updated file.

HOME BUTTON FOR THE GITA PAGE
Open gita/index.html in a text editor. Right after the <body> tag add this line:
<nav style="padding:12px 16px"><a href="../" style="color:#5A1626;font-weight:600;text-decoration:none;border:1px solid #ccb;border-radius:999px;padding:8px 14px;background:#FFFCF3">← Home</a></nav>
