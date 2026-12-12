# Cinexphere website — setup

Files:
- `index.html`: the whole website (HTML, CSS and JS in one file)
- `admin.html`: the admin page where staff sign in to add products and upload photos
- `assets/cinexphere-logo-white.png`: the logo used on the site (white wordmark with a plum X, no grey band). It's also built into `index.html`.
- `assets/cinexphere-logo.png`: the original logo with the charcoal band, kept for reference
- `google-apps-script.gs`: the backend. It saves form leads to Google Sheets, sends email alerts, runs the AI chat (Audio Advisor), and stores products and their photos

## 1. Connect the forms to Google Sheets and email (about 5 minutes)

1. Create a new Google Sheet, for example "Cinexphere Leads".
2. In the sheet, open **Extensions → Apps Script**. Delete the sample code and paste in all of `google-apps-script.gs`.
3. Change `NOTIFY_EMAIL` at the top to the client's email address. To send alerts to more than one person, separate the addresses with commas.
4. Click **Deploy → New deployment**. For the type, choose **Web app**, then set:
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Click **Deploy** and approve the permissions it asks for. Google will warn that the app is "unverified"; click **Advanced → Go to project**.
6. Copy the **Web app URL**. It ends in `/exec`.
7. Open `index.html`, find this line, and paste the URL in its place:
   ```js
   const SCRIPT_URL = 'PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE';
   ```

Each form submission then:
- adds a row to that form's own tab (Home Theatre Consultation, Product Enquiry, Sell / Trade-In, Import Request, Newsletter)
- adds a summary row to the **All Leads** tab, with a "Status" column you can use as a simple CRM
- sends an email alert to `NOTIFY_EMAIL`, with Reply-To set to the customer
- sends the customer a thank-you email (to turn this off, set `SEND_AUTO_REPLY = false`)

If you edit the script later, publish the changes with **Deploy → Manage deployments → Edit → New version**.

## 2. Replace the placeholders
Search `index.html` for these and replace them:
- `+91 00000 00000`, `910000000000` (WhatsApp, also set `WHATSAPP_NUMBER` in the config block), `hello@cinexphere.example`, `[Your address here]`
- the same contact details and hours in `BUSINESS_INFO` in `google-apps-script.gs`, so the chat gives the right answers
- the pre-owned sample listings in the `#preowned` section. You don't need to edit these by hand: as soon as you publish a pre-owned product in the admin page (section 8), it replaces them.
- the home theatre package names (Essential / Signature / Reference)
- budget ranges, which are currently in ₹

## 3. Hosting
This is a static site with no build step. It is set up for **Vercel**, connected to the GitHub repository, so every change pushed to `main` goes live automatically.

**First deploy (about 5 minutes):**
1. Go to **vercel.com** and choose **Sign Up → Continue with GitHub** (or sign in).
2. Click **Add New… → Project**. Under "Import Git Repository", find **Cinexphere** and click **Import**. If it isn't listed, click **Adjust GitHub App Permissions** and give Vercel access to the repository.
3. Leave the settings as they are: Framework Preset **Other**, no build command, root directory `./`. Click **Deploy**.
4. After about a minute you get a live address such as `https://cinexphere.vercel.app`. The admin page is at `/admin`.

**Own domain:** in the Vercel project, open **Settings → Domains**, add the domain (for example `cinexphere.com`), and follow the DNS instructions Vercel shows at the company where the domain was bought.

What the repository sets up for Vercel:
- `vercel.json`: short addresses (`/admin` instead of `/admin.html`), basic security headers, and an admin page that search engines skip and other sites can't embed.
- `.vercelignore`: keeps `SETUP.md`, `README.md`, `google-apps-script.gs` and the sound demo in the repository but off the public website.

Other hosts (Netlify, Hostinger, any cPanel host) work too: upload `index.html`, `admin.html` and the `assets` folder. The logo is built into both pages.

## 4. Landing page settings
These settings sit at the top of the `<script>` in `index.html`:
- `HERO_PALETTE = 'bloom'` (the default): the hero first appears in monochrome, then colour spreads outward from the cursor over about 3 seconds. `BLOOM_DELAY` and `BLOOM_DURATION` control the timing. `'iridescent'` shows colour from the start, and `'brand'` stays monochrome. The brand guidelines don't allow gradients, neon or new colours, so the colour versions need the brand owner's sign-off.
- `INTRO_ONCE_PER_SESSION = true` plays the countdown only on a visitor's first page load in a session. Set it to `false` to play it on every load.
- Visitors who have "reduce motion" turned on in their device settings skip the countdown automatically.

## 5. Brand-guideline notes
- Plum (#982C70) is used only for the logo X, filled buttons and selected form chips. It never appears as text on dark backgrounds.
- Fonts are Montserrat (headings) and Inter (everything else), in weights 400 and 500 only.
- The services section uses the seven official service names, in the official order.
- The countdown digits are Montserrat rendered as pixels, so no extra typeface is introduced.

## 6. Hero sound
- Sound starts on the visitor's first click or tap in the hero, because browsers block sound until someone interacts with the page. The **Sound on/off** toggle sits at the bottom right of the hero, and the page remembers a visitor's mute for the rest of their visit.
- The music is an original rock band generated live in the browser: drums, bass, two distorted rhythm guitars (one hard left, one hard right, for real stereo width) and a lead guitar. The song is an E minor progression at 132 bpm. There's no audio file and no copyrighted song.
- How it responds to the cursor:
  - **Still:** kick, hi-hats, bass and ringing guitar chords, quietly.
  - **Moving:** snare and palm-muted guitar chugs join in.
  - **Fast:** a crash, open hi-hats, and a lead guitar that climbs higher the faster you move.
  - **Very fast:** double-kick and quicker lead runs.
  - **Throughout:** speed also raises the key, by up to +5 semitones, changing on the beat so the band stays together. It also raises the volume from 30% to 85%. Left/right position pans the mix. Clicking hits a crash cymbal with a chord stab. When the cursor stops, the band eases back down over a few seconds.
- A limiter on the output keeps the full band from distorting.
- `cinexphere-sound-demo.mp3` is a 20-second recording: still, then moving, then fast, then a click, then still again.
- To use your own track instead, put a looping MP3 in `assets/` and set `MUSIC_URL = 'assets/your-track.mp3'` at the top of the `<script>`. Cursor speed then speeds the track up slightly, raising its pitch, and makes it louder. Only use music you have the rights to.
- The sound fades out when visitors scroll past the hero or switch browser tabs.

## 7. AI chat: Audio Advisor

The **Audio Advisor** button at the bottom right opens a chat. It answers visitors' questions about stereo, home theatre, pre-owned equipment and imports. When a visitor is ready, it collects their name and phone or email (only with their agreement) and saves them as a lead. It can also open the right enquiry form, already filled in, or hand them to WhatsApp.

How it works: the browser sends each message to your Google Apps Script (the same web app as the forms). The script asks Claude, Anthropic's AI model, for the reply. **The API key stays in Google's servers and never reaches the browser.**

### Turn it on (about 5 minutes, after section 1)
1. Create an Anthropic API account at **console.anthropic.com**, add billing, and create an API key under **API Keys**. Treat the key like a password.
2. In Apps Script, open **Project Settings** (gear icon) → **Script properties** → **Add script property**:
   - Property: `ANTHROPIC_API_KEY`
   - Value: your key
3. Paste in the latest `google-apps-script.gs` if you haven't already, then publish a new version: **Deploy → Manage deployments → Edit → Version: New version → Deploy**. The web app URL stays the same.
4. Optional check: in the Apps Script editor, choose the function `testChat` and click **Run**. The log should show a reply about 5.1.2 speaker layouts. (The first run asks for permission to connect to an external service. Approve it.)

Until the key is added, or if `SCRIPT_URL` is not set, the chat tells visitors it isn't connected yet and offers WhatsApp and the consultation form instead.

### What the advisor knows
Everything it says about the business comes from `BUSINESS_INFO` at the top of `google-apps-script.gs`: services, categories, packages, process, showroom address, hours and contact details. Edit it in plain English and publish a new version. The advisor is told never to invent prices, stock, brands or delivery dates. If you want it to mention brands you carry or current pre-owned stock, add them there.

It replies in the visitor's language, keeps answers short, and follows the brand tone (no exclamation marks, no hype).

### Chat leads
When a visitor agrees to be contacted, the chat saves one row to a new **AI Chat** tab (name, phone, email, city, interest, budget, timeline, notes and the full transcript), adds a row to **All Leads**, and emails `NOTIFY_EMAIL`. If the visitor gave an email address, they also get the usual thank-you email.

### Cost and limits
Each visitor message is one call to the Claude API, using the `claude-opus-5-5` model at low effort. Expect roughly 1 to 3 US cents per message, so a typical 8-message conversation costs about 10 to 25 cents. Settings at the top of the script:
- `CHAT_DAILY_LIMIT = 500`: messages per day for all visitors combined. This is a hard cap on spend (about $5 to $15 a day at most). When it's reached, the chat points visitors to WhatsApp and the forms until midnight.
- `CHAT_SESSION_RATE_LIMIT = 15`: messages per conversation per 10 minutes, which stops one visitor flooding the bot
- `CHAT_MAX_USER_MESSAGES = 30`: the longest conversation allowed. After that, it suggests the form.
- `CHAT_MAX_MESSAGE_CHARS = 1000`: the longest single message

To control cost further, also set a monthly spend limit in the Anthropic Console under **Settings → Limits**. You can change `CHAT_MODEL` to a smaller model, such as `claude-sonnet-5-5` or `claude-haiku-5-5`, for lower cost per message. Test the replies after any change.

### On the website
- Conversations are kept for the browser tab session, so they survive page reloads and are cleared when the tab closes. The reload button in the chat header starts a new conversation.
- Any link with `data-chat` opens the advisor. Example: `<a href="#" data-chat="What does Dolby Atmos need?">Ask</a>` opens the chat and asks that question. `data-chat=""` opens it empty. The Contact section has one ("Ask our Audio Advisor").
- The floating WhatsApp button has been replaced by the chat button. WhatsApp is still in the chat header, in the chat's handoff buttons, and in the footer.
- Privacy: tell visitors in your privacy policy that chat messages are processed by an AI provider (Anthropic) and that the details they choose to share are stored in your Google Sheet.

## 8. Admin page: products and photos

Staff manage products at **yoursite.com/admin.html**. They sign in, then:
- **add a product**: photos, name, New or Pre-Owned, category, brand, model, condition, price (shown or hidden), a short description, a full description, specifications, what's included, and whether it's featured
- **upload photos** by dragging them in or choosing them, on a computer or a phone. Up to 12 per product. Large photos are resized automatically before upload. The first photo is the cover; photos can be reordered or removed.
- **publish, save as draft, or mark as sold**. Drafts are not shown on the website. Sold items stay on the site with a "Sold" label until they're deleted, which shows visitors that stock moves.
- **edit or delete** products. Deleting a product, or removing a photo, moves the photo to the Google Drive bin, where it can be recovered for 30 days.

Where things are stored:
- Product details go in a **Products** tab in the same Google Sheet as the leads. You can also edit products directly in that tab; the admin page and website read from it.
- Photos go in a Google Drive folder called **Cinexphere Product Images**, created automatically on the first upload. Each photo is shared as "anyone with the link can view", so the website can show it. Nothing else in your Drive is shared or changed.

### Set up the admin account (about 3 minutes, after section 1)
1. In Apps Script, open **Project Settings** (gear icon) → **Script properties** → **Add script property** twice:
   - `ADMIN_USERNAME`: for example `cinexphere`
   - `ADMIN_PASSWORD`: a strong password of **at least 10 characters**. Use a password manager.
2. Paste in the latest `google-apps-script.gs`, then publish a new version: **Deploy → Manage deployments → Edit → Version: New version → Deploy**. Approve the new **Google Drive** permission when asked; it's needed to save photos.
3. Open `admin.html`, find this line near the bottom, and paste the same Web App URL you used in `index.html`:
   ```js
   const SCRIPT_URL = 'PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE';
   ```
4. Upload `admin.html` with the site, open it, and sign in.

### On the website
- Published **New** products appear in a new **In the Showroom** section, after Collections. The section stays hidden until there's at least one.
- Published **Pre-Owned** products replace the sample listings in the Certified Pre-Owned section.
- Featured products show first. You can also set a sort order (lower numbers first). After that, the most recently updated show first. Each section shows 8 products, then a "Show all" button.
- Clicking a product opens a detail view with a photo gallery, price (or "Price on request"), description, specifications and what's included. Visitors can:
  - **Enquire**, which opens the product form already filled in
  - **Ask the Audio Advisor** about the product
  - **WhatsApp you**, with a link to that product
- Every product has its own link (for example `yoursite.com/#product-P1ABC`). Visitors who open a product link skip the countdown intro. Use these links in Instagram or WhatsApp posts.
- The Audio Advisor knows your published stock and listed prices, so it can answer "do you have any floorstanding speakers?"
- Changes appear on the website within about 5 minutes (the list is cached for speed).

### Security notes
- Change the username or password at any time in Script properties. Changing the password signs everyone out straight away.
- After 8 wrong sign-in attempts, sign-in pauses for 15 minutes. Admins are signed out after 6 hours without activity.
- Anyone who can edit the Google Sheet or the Apps Script can see the password in Script properties, so share edit access only with people you trust.
- `admin.html` is hidden from search engines. It's harmless without the password, but don't link to it from the website.
- **Google Workspace accounts:** some organisations block "anyone with the link" sharing. If uploads fail with a message about link sharing, use a Google account that allows it, or ask the Workspace admin to allow link sharing for this account.
