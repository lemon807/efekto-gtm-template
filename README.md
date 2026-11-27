# Efekto - Meta Pixel + automatic lead events (Google Tag Manager template)

Tag template for [Efekto](https://efekto.ai) customers who manage their website code with Google Tag Manager.

It adds:

- the Meta (Facebook) Pixel of the brand set up in Efekto, with `PageView`,
- Efekto's automatic events: `Lead` when a form on the page is sent, `Contact` on phone / email / WhatsApp taps,
  `Schedule` on booking links (Calendly, Booksy, Google Calendar booking pages),
- hidden `fbclid` / `fbc` / `fbp` fields in forms, so leads sent to Efekto by form webhooks are matched to the ad click.

## Setup

1. In Google Tag Manager open **Tags → New → Tag Configuration → Discover more tag types in the Community Template Gallery**
   and pick **Efekto - Meta Pixel + automatic lead events**.
2. Paste the **Meta Pixel ID** shown in Efekto (Account → Website code - the digits in `fbq('init', '…')`).
3. Trigger: **All Pages**. Save, then **Submit → Publish**.
4. Back in Efekto click **Check installation**.

## What it loads

| URL | Why |
|---|---|
| `https://connect.facebook.net/en_US/fbevents.js` | Meta Pixel library |
| `https://efekto.ai/t/efekto-events.js` | Efekto automatic events (can be turned off in the tag) |

The template sends no data to Efekto by itself. Events go to Meta through the Meta Pixel. Cookie consent: use the tag's
Consent Settings in Tag Manager (for example require `ad_storage`) if your site uses a consent banner.

Privacy policy: https://efekto.ai/privacy - Terms: https://efekto.ai/terms - Support: hello@efekto.ai

## License

Apache 2.0 - see [LICENSE](LICENSE).
