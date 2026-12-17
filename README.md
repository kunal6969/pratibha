# Pratibha Thapliyal · Frontend and backend handoff

This website introduces Pratibha’s story and coaching. It is a single static page built with HTML, CSS and browser JavaScript. The public experience ends at the consultation and service links. Those links will send visitors to a separate portal for sign-in and services.

The export contains the published Sites v19 frontend, including the footer headed “A note from Pratibha.” The original `dist/` files and assets are included as committed. The repository root adds Vercel configuration and this guide.

## Run and deploy

1. Extract the ZIP. Open the `pratibha-frontend-vercel` folder containing `vercel.json`. Commit its contents, including `dist/`, to a Git repository you can import into Vercel.
2. In Vercel, import that repository as a project. Choose the repository root containing `vercel.json` as the Root Directory. The config selects **Other**, skips the build command and serves **dist**. No dependencies or environment variables are required for this frontend.
3. Deploy and open the URL Vercel assigns. If a dashboard setting needs to be set manually, use **Other**, leave the **Build Command** empty and set **Output Directory** to `dist`.

For a local preview, run this from the folder containing `vercel.json` and open `http://localhost:8000`.

```bash
python3 -m http.server 8000 --directory dist
```

Vercel serves the files inside `dist/` at the site root. For example, `dist/script.js` becomes `/script.js`. URL fragments such as `/#transformation` belong to the same page and are handled in the browser. See [Vercel build settings](https://vercel.com/docs/builds/configure-a-build) and [vercel.json configuration](https://vercel.com/docs/project-configuration/vercel-json).

The ChatGPT Sites audience controls are provided by the original host. Set access separately in your Vercel project if this deployment should be restricted.

## File map

| File or folder | Responsibility |
| --- | --- |
| `vercel.json` | Tells Vercel to serve the static site from `dist/`. |
| `dist/index.html` | Page structure and copy, hero and podium, coaching, services, transformation, journey, press, videos and footer. Also contains social links, the photo viewer and the sign-in placeholder dialog. |
| `dist/style.css` | Typography, layouts, layers for podium and portraits, comparison clipping, carousel transitions, footer, responsive breakpoints and reduced-motion rules. |
| `dist/script.js` | Consultation routing, section navigation, before/after comparison, photo viewer, optional layout preview, scroll reveals, embers, parallax and footer year. |
| `dist/layouts.js` | Photo captions and four optional transformation layouts. The regular page uses the comparison view. `?layout=A` through `?layout=D` open the corresponding layout previews. |
| `dist/journey.js` | Ordered journey photos and captions, carousel rendering, gesture and keyboard handling, image loading and photo viewer integration. |
| `dist/media.js` | Press and YouTube lists and the reusable carousel logic for both. |
| `dist/assets/` | Local fonts and their licenses, backgrounds, cutout portraits and transformation photos. `journey/` contains WebP gallery images and 360/720 px variants. `press/` contains publisher thumbnails. |

The scripts use deferred classic script tags. In particular, `layouts.js` supplies data to `script.js`, and `journey.js` calls the photo viewer defined in `script.js`. `media.js` runs independently. When changing markup, preserve IDs and data attributes that the scripts query, especially `#public`, `#stage`, `#viewer`, `#login`, `data-carousel` and `data-login`.

## What happens in the browser

- **Hero and scrolling.** The browser selects the appropriate cutout size from the hero picture element. CSS positions the athlete and podium. Scroll and resize updates share a `requestAnimationFrame` callback. Section visibility drives ember and parallax effects, with adjustments for mobile and reduced-motion preferences. An intersection observer reveals selected content as it enters view. The header holds the consultation link and changes appearance on scroll.
- **Transformation.** There are two Before photos and three After photos. A keyboard accessible range input updates CSS `--split` to reveal more of either side. Each side cycles its own photos with controls or a swipe. The After set includes the square family photo. Images are prepared as the comparison approaches the viewport.
- **My Journey.** The 15 entries loop in order with arrows, keyboard controls and pointer gestures. The script assigns responsive thumbnails to nearby cards. Opening the active card shows a native dialog and loads the full-size image when available. The active index and open photo live in page memory.
- **Press and videos.** Both carousels load nearby thumbnails as the user approaches the section. The press reel links to 11 original articles. LatestLY displays text because its image was unavailable. The video reel uses YouTube thumbnails with local fallbacks and opens the five videos on YouTube. Carousel positions reset on reload.
- **Social and footer.** Social icons link directly to the three platforms. The footer adds a consultation link, a return to the hero through `#home` and a copyright year set from the browser date.

There are no frontend API calls for user data, backend endpoints, accounts, payment flows or persistent application state. All primary website content is served from the export. The video thumbnails request images from YouTube.

## Backend integration

The integration point is **`const loginUrl` near the top of `dist/script.js`**. Seven anchors in `index.html` carry `data-login`. They cover consultation links in the header, coaching, services and footer, plus Explore Services, Personalised Diet Plan and Start Your Transformation. They all use the same destination.

While the URL is empty, these links open the **Coming soon** dialog. When the portal is live, set the constant to its public HTTPS sign-in page and redeploy the frontend. For example, replacing the sample domain with your own gives:

```js
const loginUrl = 'https://portal.example.com/login';
```

This value is public browser configuration. Keep OAuth credentials, session signing keys and database access in the portal environment. The browser follows a normal link, so this handoff does not require a cross-origin API request. The current handoff carries no service intent, user details or authentication token. Add a service parameter only if you later want users to land in a specific area of the portal after signing in.

### Brief to paste into an AI backend coder

> Build a separate authenticated portal for Pratibha Thapliyal. The marketing frontend is a static Vercel site whose seven service links will all point to one public HTTPS sign-in page. Provide Google sign-in and an account sign-up option. After successful authentication, take the user to the portal where they can register, book a consultation and request or view their personalised diet plan. The portal owns session handling, access control and user records. Keep all private data and secrets on the portal side. Give me the final login URL to put into `loginUrl` in `dist/script.js`. The existing frontend passes no tokens or service identifiers and expects no response payload.
