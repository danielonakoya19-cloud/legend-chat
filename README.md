# Legend Chat — social app prototype and backend scaffolds

Legend Chat is a responsive social-app prototype with Supabase Auth and LiveKit server scaffolds. Local provider credentials are now in the gitignored, mode-600 `.env`; no hosted database migrations, calls, or payment transactions have been executed. Secrets shared in chat should be rotated before production.

## Included

- **Authentication UI:** use name, email, and password to sign up or sign in. No phone, SMS, or signup confirmation email is part of the intended flow; disable Supabase **Confirm email** to return a session immediately. Password recovery still uses email. The browser is not the authority for account identity.
- **Social prototype:** profiles, friend requests, a local feed, comments, likes, chats, settings, themes, and the Browser view. Most of this remains demo/local state rather than cross-device Supabase data.
- **Photo/video posts and hashtags:** the Home composer accepts a caption plus an image or video, requires a per-file ownership/permission attestation before posting media, renders hashtags as discovery filters, and stores media blobs in browser IndexedDB. It is device-local only; virality is not promised.
- **Character setup:** call buttons open a prototype Setup flow. Avatar images require a rights confirmation. The voice direction is a separately licensed synthetic preset, but this build has no preset selected or licensed and no iOS/Safari-tested on-device pipeline; the preset selector is therefore unavailable and **Continue stays disabled**. Uploaded voice samples remain optional, local Settings previews and never unlock or feed the call pipeline. Voice-only setup keeps the camera and character image off.
- **Disclosure copy:** setup describes only the planned future use of an avatar and licensed synthetic voice preset. It does not claim that a call or stream is currently altering anyone’s voice. No call or broadcast is started from the browser.
- **Livestream prototype:** a Live page and sample room preview include viewer chat and gift-entry UI. The sample rooms are clearly marked as demos, not broadcasts.
- **Supabase foundation:** `supabase/schema.sql` is an aggregate convenience script. The ordered migrations create profiles with avatar/banner rights attestations, friendships, messages, social posts with per-media rights attestations, hashtags, private media/character-asset buckets, live-room metadata, and a server-only gift order/ledger foundation with RLS.
- **LiveKit API:** token and host-room routes remain hard-gated by a source-level false safety latch; setting `CHARACTER_TRANSFORMS_ENABLED=true` alone cannot issue tokens or create a room. The browser does not publish or subscribe to LiveKit media. The remaining server contract is legacy scaffolding and must be updated for a licensed preset before the safety latch can ever be reviewed for removal.

## Run locally

Use Node.js 20 or newer:

```bash
cp .env.example .env
# Edit .env locally; do not commit it or paste secrets into chat.
npm install
npm start
```

The server binds to `0.0.0.0` and defaults to port `8000`. If needed, set `PORT`. Set `TRUST_PROXY_HOPS` to the actual number of trusted reverse-proxy hops (leave it at `0` for direct local development). `/api/health` reports provider-configuration flags; `/api/config` exposes only public browser configuration. The server serves the app, public client config, and dialing-code file without exposing the rest of the workspace as static files.

## No-card signup deployment to Netlify

For a no-card Auth test deployment, this project can run as a static frontend with a small `public-config.js` file—no Netlify environment variables or functions are needed. Browser signup/login/recovery call Supabase Auth directly. The locked LiveKit/Paystack server scaffolds are not deployed by this option, and social/feed/chat data remains prototype-local. Netlify Free is advertised as no-card and has a hard monthly credit limit with no auto-recharge, so usage pauses at the limit rather than generating an overage charge ([Free plan announcement](https://www.netlify.com/blog/introducing-netlify-free-plan/), [current credit limits](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/)).

`public-config.js` contains only the Supabase project URL and publishable/legacy anon key, which are intended for browser use; it must never contain a service-role/secret key. Supabase says the publishable key is safe to expose when RLS and least-privilege policies protect database access ([Supabase key guidance](https://supabase.com/docs/guides/database/secure-data)).

1. Download the Netlify source bundle, then update the GitHub repository `ebitifemav502-ux/legend-chat` on branch `main` with its files. The root `netlify.toml` sets the build command and `dist` publish directory.
2. Import that repository in Netlify and publish the production site publicly. No Netlify environment variables are required for this static Auth setup. Copy the resulting HTTPS `*.netlify.app` URL.
3. In Supabase **Authentication → URL Configuration**, set **Site URL** to the exact Netlify origin and add `https://<your-site>.netlify.app/**` to **Redirect URLs**. Keep the Email provider enabled. To use the requested no-confirmation signup flow, open **Authentication → Sign-in / Providers → Email** and turn off **Confirm email**. New signups should then return a session immediately; no signup-confirmation email or SMTP setup is needed. If this setting remains on, the app stops at signup and displays a setup message instead of a confirmation-email screen.

The Render Blueprint remains available as another option, but Render is asking for a payment card in this account. For this user's no-card requirement, use Netlify instead.

## Deploy an Auth test instance to Render

The root `render.yaml` defines a single Node web service with `npm ci`, `npm start`, and `/api/health` as its health check. It uses Render's Free plan for testing; Free web services can sleep after inactivity and are not recommended for production. Upgrade before relying on the app for real users.

1. Put this project in a Git repository and push it to a Git provider supported by Render. `.env` and `node_modules` are ignored; **never commit `.env` or paste secrets into the Blueprint file**.
2. In Render, choose **New → Blueprint**, connect the repository, and deploy `render.yaml`. On the initial setup, supply `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in Render's environment-variable prompt. The publishable key is intended for browser use; the service-role key is deliberately not included and must never be exposed to the browser. Email/password signup does not require the service-role key.
3. After deployment, copy the actual HTTPS URL shown on the Render service. The app uses its current origin as the Auth callback by default; leave `AUTH_REDIRECT_URL` unset unless you deliberately need to override it.
4. In Supabase **Authentication → URL Configuration**, set **Site URL** to the exact Render HTTPS origin (for example, `https://your-service.onrender.com`, without `/api`). Add the same site's path pattern to **Redirect URLs** (for example, `https://your-service.onrender.com/**`; see [Supabase redirect URL matching](https://supabase.com/docs/guides/auth/redirect-urls)). Do not use `localhost:3000` unless the app truly runs there. The app's local default is `http://localhost:8000`.
5. Keep the Email provider enabled and turn off **Confirm email** to use the no-confirmation signup flow. Do not add phone/SMS settings; SMTP is not needed for signup.

The blueprint sets one trusted proxy hop for Render's edge. If you add a CDN or another proxy in front of Render, re-check the proxy chain and adjust `TRUST_PROXY_HOPS` accordingly.

## Supabase Auth and database

1. Create a Supabase project and set `SUPABASE_URL`, `SUPABASE_ANON_KEY` (or `SUPABASE_PUBLISHABLE_KEY`), and `SUPABASE_SERVICE_ROLE_KEY` in the server environment. **The service-role key must never reach browser code.**
2. Apply migrations in order:
   - `supabase/migrations/20261207000000_legend_chat_schema.sql`
   - `supabase/migrations/20261207010000_legend_chat_media_live_gifts.sql`

   `supabase/schema.sql` contains both transactions as a convenience for a fresh database. Do not apply the aggregate file after separately applying its migrations.
3. Keep the **Email** provider enabled and turn off **Confirm email** under Authentication → Sign-in / Providers → Email before signup testing. The app expects Supabase to return a session immediately; if the setting is left on, Supabase will send a verification email and the app will show a setup error rather than a confirmation screen. No SMS provider or phone auth is required.
4. Add the app’s current origin to Supabase Auth → URL Configuration → Redirect URLs (and set the production Site URL when you deploy). The signup and password-reset email links return to the origin that submitted the form. The email-change template is no longer part of signup; its local file remains for reference.
5. Test duplicate-email attempts, password login/reset, and rate limits only after disabling **Confirm email**. The last read-only check showed email signup enabled, phone auth disabled, and email auto-confirm off (so confirmation was then required); this dashboard setting has not been changed from the workspace. No real signup or confirmation email has been sent from this workspace.

The media/live/gift migration adds private Supabase Storage buckets. Character asset metadata requires `rights_attested = true`, and storage object paths must begin with the uploader’s account UUID. The database policies restrict character assets to their owner. Profile images/banners and post media also carry rights-attestation fields; a media post without attestation is rejected for new writes. When Supabase Auth and Storage are configured, the character setup uploads through the signed-in user’s bearer token and records the rights attestation; without Supabase configuration, it saves only to this browser’s IndexedDB.

## LiveKit API scaffolds

Set `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET` on the server only. The secret is never returned by `/api/config`.

- `POST /api/livekit/token`, `POST /api/livekit/live/streams`, and `POST /api/livekit/live/token` are unavailable while the source-level on-device pipeline latch is false, even if the environment flag is set. No call token or host publishing room is issued.
- `GET /api/livekit/live/streams` lists active rooms for a signed-in user; `POST /api/livekit/live/streams/:streamId/end` lets a host end their active room.
- The dormant token/host code still expects the older rights-confirmed voice-asset rows. It is **not compatible with the selected licensed-preset direction** and must be redesigned around a server-verified preset allowlist and validated on-device client before any gate change.

These endpoints are server scaffolds, not a finished calling product. Current local sample friend IDs are not real Supabase account UUIDs. The selected direction is **on-device processing, iOS/Safari first**, with a licensed synthetic preset as the planned voice target. No preset is selected, licensed, or validated in this build. Uploaded voice samples are optional Settings previews with rights confirmation only; they are not used to create, train, clone, or convert a synthetic voice. The caller-mic-to-preset pipeline, motion model/runtime, and rigged/animated character renderer are **not implemented** or benchmarked on iPhones. [ONNX Runtime Web’s compatibility table](https://onnxruntime.ai/docs/get-started/with-javascript/web.html) lists CPU WebAssembly support on iOS Safari but not its WebGPU execution provider, so real-time latency/performance must be measured on target hardware before enabling calls. Publishing/token issuance is protected by both `CHARACTER_TRANSFORMS_ENABLED=false` and a source-level false safety latch; the environment flag alone cannot enable the routes. The legacy token/host scaffolds still expect uploaded voice-asset rows and must be redesigned around a licensed preset allowlist before that latch can be reviewed. The browser has no LiveKit client bundle, media connection UI, signaling/reconnect handling, or stream publishing/subscription. Character image storage can use Supabase Storage when configured, but voice preview files in Settings remain in page memory and feed-media cloud upload is not implemented. The local Setup flow saves an authorized avatar image locally (or to private Supabase Storage when configured), keeps Continue disabled, and does not request camera/microphone access or place a call/broadcast.

## Gifts and payments

The database includes a server-owned card-only gift order/ledger, multi-currency price rows, and an atomic/idempotent credit RPC. **Paystack is now the selected provider.** The backend has hosted checkout initialization, a catalog endpoint, a user-verified status endpoint, a callback handler, and signed webhook verification. Checkout requests force Paystack’s `channels: ['card']`; the server derives the amount from an active database price, verifies transaction reference, status, amount, currency, card channel, and order metadata, then credits the ledger once. Client requests cannot mark an order paid.

API scaffold: `GET /api/gifts/catalog?currency=NGN` returns active prices in the configured merchant allowlist; authenticated `POST /api/gifts/checkout` accepts `{ streamId, priceId, quantity }` only for an active stream and verified buyer email; `POST /api/gifts/verify` accepts the returned reference; Paystack redirects to `GET /api/gifts/paystack/callback`, and its signed events go to `POST /api/payments/paystack/webhook`. There is not yet a real stream/gift-picker UI wired to these routes.

**Real checkout is still disabled in this workspace:** the live Paystack secret is configured locally, but the webhook secret and callback/return URLs are blank, the currency allowlist is empty, and no live room or active gift prices are configured. No charge can be made from the sample-room controls. The selected merchant-market target is **Nigeria**; keep the allowlist empty until the account’s enabled currencies and card eligibility are confirmed. To enable checkout later, supply the webhook signing secret, reachable HTTPS callback and return URLs, confirmed `PAYSTACK_ALLOWED_CURRENCIES`, active gift prices, and a real stream. The allowlist is a hard server-side gate for both catalog and checkout. Paystack documents different transaction currencies and card eligibility by market; merchant onboarding, cross-border card eligibility, and the currencies enabled on that specific account must be confirmed with Paystack. This is not universal country access, and the app relies on merchant/currency configuration and Paystack-hosted checkout rather than guaranteeing a buyer's country. Cards are entered only on Paystack-hosted checkout, never on Legend Chat servers. Refund handling and final merchant/compliance validation remain outstanding.

## Prototype boundaries and privacy

- Profile photos/banners, chat images, feed photo/video uploads, and character avatar images require rights confirmation before use. Local posts/messages/profile data record those attestations. Uploaded voice samples require a separate preview-only rights confirmation; they stay in page memory and are never used to create, train, clone, or convert a synthetic voice. Use only assets you own or have explicit permission to use. These are browser-side prototype checks, not server-side enforcement.
- Disclosure copy uses future/conditional wording: if a later call or broadcast is enabled, it will use a character avatar and a licensed synthetic voice preset. The prototype does not claim that anyone’s voice is currently altered, and it starts no call or broadcast.
- Social feed posts, friend requests, messages, likes/comments, settings, and media uploads are not yet persisted to Supabase from the UI. Browser IndexedDB and localStorage are not a production media store.
- In this unconfigured workspace preview, paid gifts are disabled; no charge is made and no gift is credited. The Paystack API scaffold is not connected to the sample-room buttons or a real livestream UI.
- Profile photos and old message attachments remain local; view-once images are not secure disappearing media.
- The in-app browser forwards searches and destinations to selected sites; do not enter sensitive information there.
- Location is typed by the user; the app does not request GPS. Several notification, presence, and privacy preferences are local-only.
- Add a nonce-based Content Security Policy and an explicit `frame-ancestors` policy before any production deployment; this scaffold permits inline scripts and iframe embedding for the workspace preview.

## Checks

- `node --check server.js` validates server syntax.
- `npm run test:paystack` exercises the routes against a mocked Supabase REST/Auth server and a mocked Paystack API. It checks the merchant-currency allowlist, card-only initialization, hosted checkout, server-side transaction matching, callback/webhook signatures and freshness, retries, and idempotent ledger credit. **It does not contact or validate a real Paystack or Supabase project.**
- The local Auth/UI smoke harness at `/tmp/orbit-auth-smoke.js` is temporary. It covers mocked email/password signup, the legacy confirmation-link callback, immediate-session signup, login, recovery, and core UI paths; it does not send email or validate a real Supabase Auth, SMTP, LiveKit, or storage flow.
- SQL files were parsed with `pglast` for syntax, but migrations were not applied or executed against PostgreSQL/Supabase.

The country dialing-code list is adapted from `annexare/Countries`; attribution and the MIT license notice are included in `index.html` and `country-codes.js`.
