# Runpod referral bonus: how much you'll actually get, the 4 eligibility rules, and why some sign-ups never see it ($5–$500 explained)

The Runpod referral bonus is a one-time credit that both you and the person who shared the link receive once a new user tops up $10. Non-European users get a random weighted amount between **$5 and $500**; European users get a flat **$5**. Runpod's own docs state the real odds plainly: most people receive $5, and about 96% receive $10 or less. To qualify at all, you must sign up with **Google SSO** and be a brand-new user who adds at least **$10**.

Runpod is a GPU cloud provider used heavily for image generation, video generation, and ML development. There is no free trial anywhere on the site as of December 2026, which makes this referral credit the only free balance a regular new user can get. That's worth 10 minutes of care, because the bonus is easy to forfeit.

> **Quick summary**
> - Most new users get **$5** in credits; the $500 top of the range is a rare draw. European users always get $5.
> - Requirements: **Google sign-up**, first-time account (created after June 15, 2025), and a first **$10 top-up**.
> - No coupon code exists. The bonus only works through a referral link at sign-up.
>
> 👉 [Open the Runpod sign-up page with the referral bonus applied](https://runpod.io?ref=9vs4cwnv)

## The four eligibility rules, verbatim from the docs

Runpod's documentation lists four conditions, and all four must hold:

1. **You sign up with Google SSO.** The docs say referrals who sign up through any other method "are not eligible for rewards." Email-and-password accounts get nothing.
2. **You're a first-time user.** If the email address ever had a Runpod account, including a deleted one, it doesn't qualify.
3. **The account was created after June 15, 2025.** Older accounts are excluded.
4. **You add at least $10.** The bonus is paid only after this first top-up.

One wording discrepancy worth knowing: the docs say the bonus lands after you **load** $10, while Runpod's marketing page says after your referral **spends** $10 on the platform. The docs version is the operative rule, but if your bonus takes longer than expected, having actually used some credits covers you under either reading.

## How to claim it without losing it

The claim happens at sign-up, in one browser session. A third-party walkthrough verified in early December 2026 went like this:

1. Sign in to the Google account you'll use, then open the referral link in that same browser. 👉 [Claim the referral bonus and create your account](https://console.runpod.io/signup?ref=9vs4cwnv)
2. A window appears saying "You've unlocked a referral bonus!" Click **"Sign up & Claim reward."** The other button, "Sign up without the bonus," does exactly what it says. There is no way to add the bonus later.
3. Go to Billing and add at least $10. The bonus credits land in your balance after that first payment clears.

The reason for the fuss: the referral code attaches to your account at the moment of registration, and Runpod's help center states it **cannot be changed manually** afterward. Open only one referral link, in one browser, and finish registration there.

## "Why didn't I get my bonus?" — the three official reasons

Runpod's help center article on missing referral bonuses (updated November 24, 2026) names three causes:

- **An older referral link was still live in your browser.** If you clicked some referral link weeks ago, that code may have been the one bound to your account.
- **You registered in a different browser or device**, or an extension or antivirus blocked cookies, so the referral relationship never attached.
- **Runpod flagged the two accounts as belonging to the same person**, and withheld the bonus. Self-referrals and referral manipulation are prohibited and can lead to account suspension.

Also note: the Billing page has **no field for a promo or coupon code** (confirmed on a live account in December 2026). Coupon-site "Runpod codes" have nowhere to be entered, because they don't exist. The referral link at sign-up is the whole mechanism.

## What the minimum $5 actually buys

Since roughly 96% of non-European recipients get $10 or less, the honest question is what $5 does. At the prices on Runpod's pricing page (updated November 26, 2026, Secure Cloud, on-demand, single GPU):

| GPU | Price per hour | What $5 buys |
| --- | --- | --- |
| RTX A5000 | $0.27 | ~18.5 hours |
| RTX 3090 | $0.50 | 10 hours |
| RTX 4090 | $0.89 | ~5 hours 37 minutes |
| RTX 5090 | $1.39 | ~3 hours 36 minutes |
| H100 SXM | $4.39 | ~1 hour 8 minutes |

Concrete workloads on an RTX 4090, based on third-party ComfyUI runs in December 2026: one fast FLUX image takes about 28.5 seconds and costs about $0.007, so $5 covers roughly **710 images**. A 5-second Wan 2.2 5B clip at 1280×704 takes about 217 seconds ($0.054), so $5 covers roughly **93 clips**. The RTX 5090 rate was raised from $1.19 to $1.39 on November 13, 2026, which is why the same $5 now buys 3h36m there instead of 4h12m.

That's a real testing budget for a hobby project, though not free compute at scale. Prices shift occasionally, so 👉 [check the current GPU rates on the official pricing page](https://www.runpod.io/pricing?ref=9vs4cwnv) before you commit.

## For the person sharing the link

If you're on the referrer side, the program pays in two parts:

- **Commissions: 5% of Serverless spend and 3% of Pod spend** for each referral's first 6 months, paid in Runpod Credits. Commissions follow actual usage, not purchases: if someone buys $1,000 of credits, you earn nothing until they run workloads.
- **The matching bonus** every time a referral loads their first $10, random $5–$500 for you too (or $5 if you're in Europe). Your location, not the link's, sets which reward you get.

Two details most summaries miss:

- **Referrals made before June 16, 2025 earn commissions indefinitely**, not just 6 months (the "beta group" in the docs). Newer referrals stop earning for you after 6 months.
- **The affiliate tier**: after 25 paying referrals you can switch to cash payouts through Partnerstack. Here the official sources disagree with each other — Runpod's console "Refer and earn" page showed **12% cash commission** for 6 months when read in December 2026, while the docs still say 10%. The console is the more recently updated source, but either way, the choice is permanent once you opt in, and you keep credits earned before switching.

There's also a creator program: publish a Pod template others use and earn 1% of their spend in credits, for as long as they use it (the template needs 1 day of total runtime first; Runpod's own example: 20 users at $0.54/hour for a week earns you $18.14).

## The fine print that decides whether this is worth it

Runpod runs entirely on prepaid credits, and its billing docs are explicit: **credits are non-refundable and cannot be withdrawn once deposited.** Your $10 minimum is a real commitment, not a hold. A few rules to know before you pay:

- Deploying an on-demand Pod requires a balance covering at least one hour of the GPU you picked. If your balance hits zero, Pods stop, and a Pod without a network volume is **deleted along with its data**.
- A stopped Pod still bills its disk at $0.20/GB/month. Terminate Pods you're done with rather than just stopping them.
- The default hourly spend limit is $80. Payment runs through Stripe; prepaid cards require $100 minimum per transaction; crypto is available after KYC; invoicing starts at $5,000; there's no PayPal.

On expiry, the official sources genuinely conflict. The docs (November 9, 2026 version) set **no expiry date** for bonus credits. Runpod's own program page, however, states "Credits are non-transferable and expire after 90 days." Nobody can reconcile that from the outside, so the safe move is to use the bonus within 90 days of receiving it.

## Other free-credit routes, for comparison

| Route | What you get | Who qualifies |
| --- | --- | --- |
| Referral bonus | One-time $5–$500 credit | Any new user with Google sign-up + $10 load |
| Startup Program | $1,000 (Starter tier) and larger venture tiers; exact amounts have changed during 2026, so check the official page | Funded startups with a product |
| Academic research | "Educational pricing," no figures published | Universities and labs; individual students case by case |
| Coupon code | Nothing — no such thing exists | Nobody |

If you're a venture-backed startup, the Startup Program credits are far larger than the referral bonus and worth applying for directly. For everyone else, the referral bonus is the only free credit on offer.

## FAQ

**Does the Runpod referral bonus expire?** Runpod's docs set no expiry, but the official program page says credits expire after 90 days. Treat 90 days as the deadline and you're covered either way.

**Can I sign up without a Google account and still get the bonus?** No. Google SSO is a hard requirement; every other sign-up method is explicitly excluded.

**Is there a Runpod promo code?** No. There is no code field on the Billing page and no published promo codes. The referral link at sign-up is the only bonus mechanism.

**Can I add a referral code after I've already signed up?** No. The code binds at registration and can't be changed manually afterward. If you signed up without one, that account can't be retrofitted; a new account with a different email would be needed.

**Why is my bonus only $5 when the headline says $500?** The draw is weighted toward the bottom: most people get $5 and about 96% get $10 or less. European users get a flat $5 by design.

## The decision, in one pass

If you were going to create a Runpod account anyway, signing up through a referral link costs you nothing extra and adds a guaranteed credit (most likely $5, possibly more) plus 90 days of runway to use it. That's a yes. If you're only curious about Runpod, remember the $10 load is non-refundable and your first $5 bonus is roughly half of it back — so go in knowing you'll spend the $10 on actual GPU time.

Before you click: confirm the Google account you'll use is signed in, use that browser for the whole sign-up, and don't open other referral links first. Then:

👉 [Sign up through the referral link and claim your bonus](https://runpod.io?ref=9vs4cwnv)
