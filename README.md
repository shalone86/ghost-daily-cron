This code chooses random posts to be featured for each day. Perfect for image-focused Ghost websites.
Step 1. Copy the repository and upload it to a serverless site, like Vercel.
Step 2. Make 2 Environment Variables
GHOST_ADMIN_KEY [your key, which you can create in Ghost under custom integrations, goes here]
GHOST_ADMIN_URL [your Ghost URL goes here]
Step 3. Take the Vercel deploy URL, add /api, and post that to a cron website (EasyCron for example).
Step 4. Choose how often you want the featured images to change in your cron settings
Step 5. Publish the cron job and test it.

Weekly newsletter (api/newsletter.js)
Post /api/newsletter to your cron service once a week. Each run emails one featured image plus a 2-by-2 grid of 4 more, preferring images no earlier newsletter has featured. Free members see an invitation to give; paid members see a thank-you.
It follows the Church year, like the sdcason.com homepage. In Advent, Christmas, Lent, Holy Week, Easter and the week before Pentecost, the featured image and the first 2 grid images come from that season's tags, and other seasons' posts are left out of the rest. In Ordinary Time it works as before. The tags and dates are in the SEASONS list near the top of api/newsletter.js.
To preview without emailing anyone, open /api/newsletter?draft=1. It leaves a draft in Ghost that you can open and send yourself as a test email, then delete. Add &season-date=2026-12-04 to preview another date's season.
The function may run for up to 60 seconds (set in vercel.json). If a newsletter already went out in the last 3 days, the run is skipped, so a cron retry can't send twice.
