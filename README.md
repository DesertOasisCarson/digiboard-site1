# Vista Sign Network (VSN) landing page

A one-page, no-build static site for recruiting local advertisers onto restaurant screens in Reno, Sparks and Northern Nevada. The site uses the name Vista Sign Network (shortened to VSN). Brand colors: navy #14213D, sunset #F46A1F, teal #2A9D8F, cream #FFF1E6. Fonts: Space Grotesk (headings) and Inter (body), loaded from Google Fonts.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole page: HTML, CSS, JS, SEO tags and structured data |
| `og-image.png` | 1200x630 preview image for link shares |
| `favicon.svg` | Browser tab icon and logo |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `vercel.json` | Clean URLs and basic security headers |

## Deploy (about 10 minutes)

1. Create a new GitHub repo and push these files to the root of it.
2. In Vercel, choose Add New > Project and import the repo.
3. Framework preset: **Other**. Leave build command and output directory empty. Deploy.
4. Add your domain under Project > Settings > Domains.

## Domain and email

- Live domain: `https://vistasignnetwork.com/` (used in `index.html`, `robots.txt` and `sitemap.xml`).
- Contact email shown on the page: `vistasignnetwork@gmail.com`.

## How the forms work

Both forms ("Get a quote" for advertisers and "Apply for a Free Screen" for venues) send through [FormSubmit](https://formsubmit.co) to `vistasignnetwork@gmail.com`. There is no account or form ID. The email subject tells you which form it came from: "New VSN quote request" or "New VSN free screen application". Replying to the email replies to the person who filled in the form.

One-time activation: the first time a form is submitted from the live site, FormSubmit sends an "Activate Form" email to the Gmail inbox. Click it, then submit a test again. That test (and every one after) arrives as an email. Check the Spam and Promotions tabs if you do not see it.

Optional: after activation FormSubmit emails you a random string. Replace `vistasignnetwork@gmail.com` in both form `action` attributes with that string to keep the address away from spam bots.

## Edit pricing

Prices appear in four places in `index.html`: the pricing cards, the form's "Which spot interests you?" options, the FAQ answer (and its twin in the JSON-LD block near the top), and the meta description ("from $125 a month"). Search for `1,500` and `4,800` to find them all. If you want to hide pricing while you test, delete the `#pricing` section and the matching options and answers, and change the "from $125 a month" lines.

## SEO checklist

The page already has a Reno-targeted title, description and H1, canonical and social tags, Organization, Service and FAQ structured data, and a sitemap. After launch:

1. Add the site to [Google Search Console](https://search.google.com/search-console) and submit `sitemap.xml`.
2. Create a Google Business Profile for the business if you have a service address or a service area.
3. Get a few local links: Reno-Sparks Chamber of Commerce, local business directories, Facebook and Instagram profiles that link to the site.
4. When you are ready to grow, add one page per city (for example `/sparks` and `/carson-city`) rather than stuffing more city names into this page.
5. Add [Vercel Web Analytics](https://vercel.com/docs/analytics) to see where applicants come from.

## Replace the mockup with real photos

The hero scene is built in HTML and CSS with sample ads ("Your dental practice..."). The ads take up the bottom third of the board; change `grid-template-rows:67% 33%` on `.screen` to resize that strip. When you have a real installed screen, add a photo to the project (for example `hero.jpg`), and replace the `.scene` block in `index.html` with an `<img>` that has a descriptive alt text. Also update `og-image.png`.

## Claims to confirm before you go live

- The research figures (12% looked at, +8.1% purchase lift, 23-minute wait) come from your pricing deck. Slide 14 of the deck says to refresh them before sales use, so check the sources again.
- "Modeled" viewer counts (about 19,500 and 39,000 a year) are labeled as estimates on the page. Replace them with measured counts after your pilot.
- Policies the copy states: restaurants approve advertisers, advertisers on one screen do not compete, monthly spots cancel any time, advertisers send a mockup that you fit to the board and confirm before launch, ad design is a paid extra quoted by your sales team, and restaurants get the screen free. Change the copy if any of these are not true.
- The deck's 50% "notice your ad" assumption was set for a larger ad area. With ads at one third of the board, that rate may be lower, so treat the cost-per-person figures as provisional until the pilot.
- The page says "founding advertiser pricing" and "final terms confirmed after approval" so you can change prices as you test.
