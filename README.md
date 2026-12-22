# HealthBridge public website

Static product information and privacy disclosures for the personal HealthBridge Windows utility. This site does not run the application or handle OAuth callbacks.

## Preview and maintain

Open `index.html` in a browser. Check both navigation links, the sharing link, the email address and the system light and dark themes. Keep internal URLs relative so they work under the repository path. No build step, external assets or JavaScript are required.

Only publish the two HTML pages, `styles.css`, this README and the empty `.nojekyll` file. Never add application source, credentials, health records, databases, exports, logs or backups. Review staged files before every push. Update the policy and its date whenever data practices change.

## Publish on GitHub Pages

1. Push the website files to `main` in [the repository](https://github.com/dgerasimow/healthbridge-site).
2. Open [Settings → Pages](https://github.com/dgerasimow/healthbridge-site/settings/pages).
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose **main** and **/ (root)**, then click **Save**. Enable **Enforce HTTPS** when available.
5. Wait for the Pages deployment in **Actions**. Open **Visit site** and check both pages in a signed-out browser. Later pushes to `main` redeploy the site.

## Google Auth Platform

Expected addresses with the default Pages domain

- Application home page — https://dgerasimow.github.io/healthbridge-site/
- Privacy policy — https://dgerasimow.github.io/healthbridge-site/privacy.html

Confirm both addresses serve the current pages before entering them in Branding. Use HealthBridge as the app name. Confirm domain ownership in Google Search Console as required for verification. If necessary, configure a domain you control and update both URLs. Publishing the site does not verify the app.

Before enabling transfers, review the [Google Health data policy](https://developers.google.com/health/policies/health-api-developer-user-data-policy), including encryption at rest, in-app disclosure, consent and downstream use. The website alone cannot enforce these requirements.
