# Towrds 7: Work With Me

Static landing page for GitHub Pages. No build step. Upload everything in this folder to the root of the repo.

## Files
- `index.html` : the full page (layout, styles, and the small script at the bottom)
- `images/` : photo of David, logos and the Bookings QR code
- `m-and-a/index.html` : the GovCon M&A page (towrds.com/m-and-a/)
- `assessment/index.html` : the Business Constraint Assessment (towrds.com/assessment/)
- `privacy.html` : privacy policy linked in the footer
- `p/work-with-me/index.html` : forwards the old Substack address (towrds.com/p/work-with-me) to the new page
- `og-image.png` : preview image when the link is shared on LinkedIn, email, Slack
- favicons, `site.webmanifest` : browser tab and home screen icons
- `robots.txt`, `sitemap.xml` : for search engines
- `.nojekyll` : tells GitHub Pages to serve files as-is

## Updating seats or the quarter
Open `index.html`, scroll to the bottom, and edit the block marked "Towrds 7 settings":

    var TOWRDS = {
      quarter: "Q1 2027",
      seatsTotal: 3,
      seatsFilled: 1
    };

Change `seatsFilled` the day a seat fills. The seat panel, the "spots open" lines and every Claim your spot / Join the waitlist button update from it.

Note: the quarter and the February 15 cutoff also appear in the page text. When the quarter changes, search `index.html` for "Q1 2027", "Q2 waitlist" and "Feb" and update those too.

## Assessment answers
`assessment/index.html` scores everything in the browser and shows results on screen. Answers are not sent anywhere until a Web3Forms access key is added: search the file for `web3formsKey` and put the key between the quotes.

## Deploy
1. Create a repo and upload these files to the root of the `main` branch.
2. Settings > Pages: Source = "Deploy from a branch", Branch = `main`, folder = `/ (root)`. Save.
3. Custom domain: enter `www.towrds.com` and save (GitHub adds a `CNAME` file).
4. DNS: `www` CNAME to `<your-github-username>.github.io`. Apex `towrds.com` A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
5. Once DNS resolves, check **Enforce HTTPS**.

## After launch
- Add the site in Google Search Console and Bing Webmaster Tools, then submit `sitemap.xml`.
- Check the share preview with LinkedIn Post Inspector.
- When analytics or the LinkedIn Insight Tag are added, update `privacy.html` to say so.
