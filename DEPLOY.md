# Deploying akolabs.app (GitHub Pages)
1. Create a PUBLIC repository (for example akolabs/akolabs-site) and upload every file in this folder (including .nojekyll and CNAME).
2. Settings > Pages > Deploy from a branch > main, folder / (root).
3. Under Custom domain, enter akolabs.app and Save. Do this BEFORE changing DNS.
4. At your registrar add four A records for @ (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and optionally the four AAAA records, plus a CNAME for www pointing to <your-org>.github.io.
5. Wait for DNS (up to 24 hours), then tick Enforce HTTPS.
6. When the final policy and terms are approved, paste them into privacy.html and terms.html and delete the noindex line.
