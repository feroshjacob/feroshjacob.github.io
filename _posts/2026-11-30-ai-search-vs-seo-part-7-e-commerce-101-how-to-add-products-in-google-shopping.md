---
title: "Part 7: E-commerce 101: How to Add Products in Google Shopping"
date: 2026-11-30
permalink: /posts/2026/11/30/ai-search-vs-seo-part-7-e-commerce-101-how-to-add-products-in-google-shopping
categories:
  - ai-search-vs-seo
series: ai-search-vs-seo
series_order: 7
tags:
  - ai search
  - seo
  - ecommerce
  - google shopping
  - google merchant center
  - product feed
  - free listings
  - digital products
  - small business
image: /images/ai-search-vs-seo-part-7.png
excerpt: "How do you add a product to Google Shopping? I did it for one $27 online course: a product page on the seller's own domain, her own Merchant Center account, one website claim, shipping and returns, and a two-line feed served from the site. The feed was the easy part. The course is under review, and Google does not say whether courses are allowed."
# NAMING (Ferosh decides before publishing). Alternative for the opening paragraph's example sentence, without the business name:
# "The example is one product: "The Closet That Stays Organized", a $27 online course sold by a professional organizer in metro Atlanta."
---

<p class="align-center">
  <img src="/images/ai-search-vs-seo-part-7.png" alt="Google Merchant Center product list showing one product, 'The Closet That Stays Organized', product ID closet-course-27, price $27.00, in stock, status Under review, with 'Not showing on Google: 1' above the table." style="max-width: 100%; height: auto;" />
  <br><em>Merchant Center on 27 November: one product, Under review. The account name is cropped out.</em>
</p>

## The short version

[Part 6](https://feroshjacob.github.io/posts/2026/11/21/ai-search-vs-seo-part-6-chatgpt-helps-you-shop-claude-helps-you-build) ended on ChatGPT shopping. This is the Google side, done on one product: "The Closet That Stays Organized", a $27 online course sold by [Naomi Organizing](https://www.naomiorganizing.com/courses).

You need a product page on your own domain, the seller's own Merchant Center account (separate from a Google Business Profile), a claimed website, shipping and return settings, and a feed, a small file listing your products. The feed was the easy part. The course is under review.

## Why does Google Shopping matter for a small shop?

In 2020 Google counted "hundreds of millions of shopping searches on Google each day" ([Google, 2020](https://blog.google/products/shopping/its-now-free-to-sell-on-google)), with no newer figure on that page. A 2026 survey of 1,295 US consumers found 57% start buying journeys on Google, against 29% on Amazon ([Smarty Marketing, 2026](https://www.smarty.marketing/google-vs-chatgpt-shopping-decisions/)). Free listings are, in most cases, on by default ([Google](https://support.google.com/merchants/answer/9199328)).

## Do the big platforms do this for you?

They support Google, but none works out of the box except Etsy. Each needs a Merchant Center account created or linked, plus setup. ChatGPT is the reverse on Shopify: OpenAI says merchants need no extra work. "Not supported" means I searched OpenAI's pages and none names that platform. BigCommerce's source is from 2021, Squarespace's from 2023.

| Platform | Supports Google | Works out of the box? | What you must set up | ChatGPT | Reference |
|---|---|---|---|---|---|
| Shopify | Yes: Google & YouTube channel, "automatically syncs your products" | No: Merchant Center account needed | Install the channel; Google and Merchant Center accounts; a payment provider; refund policy and terms in the footer; contact details; shipping rates. App "Free to install"; free Shopping-tab listings for eligible US stores | Supported, no setup: "No additional work is required from individual merchants" ([OpenAI, 2026](https://openai.com/index/powering-product-discovery-in-chatgpt/)); stores "may appear to users when relevant" ([OpenAI Help](https://help.openai.com/en/articles/20001241-shopping-from-shopify-merchants-in-chatgpt)) | [Shopify](https://help.shopify.com/en/manual/online-sales-channels/google/requirements), [App Store](https://apps.shopify.com/google) |
| WooCommerce | Yes: Google Listings & Ads extension | No: "create a new Merchant Center account or link an existing account" | Install the extension, connect Merchant Center; product sync is "for free", extension price not stated | Not supported (no OpenAI page names it) | [WooCommerce](https://woocommerce.com/document/google-listings-and-ads/) |
| Squarespace | Yes: built-in Google Shopping integration | No: you "sign up for Google Merchant Center" yourself | Merchant Center account, link store, paste the verification code, verify, claim the site; US store, physical products only | Not supported (no OpenAI page names it) | [Squarespace](https://www.squarespace.com/blog/how-to-sell-on-google) |
| Wix | Yes: Google & YouTube dashboard | No: "you need to connect to a Google Merchant Center account" | Complete Google's checklist (payment option, contact details, terms with refund policy, shipping rates), match product terms, prepare products. Wix says digital and subscription products cannot be listed | Not supported (no OpenAI page names it) | [Wix](https://support.wix.com/en/article/wix-stores-adding-and-setting-up-google-shopping) |
| BigCommerce | Yes: Ads and Listings on Google app | No: merchants "connect their store to the Google Merchant Center" | Install the app, connect Merchant Center; "add products for free"; other costs not stated | Not supported (no OpenAI page names it) | [BigCommerce](https://www.bigcommerce.com/press/releases/bigcommerce-launches-ads-and-listings-on-google-giving-merchants-a-one-stop-shop-to-list-and-sync-products-for-free/) |
| Etsy | Yes: Etsy lists its sellers' products on Google itself | Yes, for eligible US shops using Offsite Ads: "There's nothing you need to do" | Nothing; free placements carry no fee, paid Offsite Ads charge a fee on sales | Partly: OpenAI's September 2025 page says US users can "buy directly from U.S. Etsy sellers right in chat" ([OpenAI, 2025](https://openai.com/index/buy-it-in-chatgpt/)); its 2026 pages do not name Etsy | [Etsy](https://community.etsy.com/forum/announcements-290/topic/now-shoppers-can-find-and-purchase-etsy-listings-directly-on-google-22456/) |

How many products on these platforms actually get listed? No platform publishes it, and Google publishes no disapproval rate. I searched their help pages and found no figure, so I offer none. My example is a custom site on none of these platforms, so it uses a two-line feed.

## How do I add a product to Google Shopping?

**1. Build a product page on your own domain.** Her "Courses" link opened a checkout page that asked search engines not to index it and had no product data. We built `/courses`: her copy, the image, the price, a buy button, Product and Offer markup (hidden labels telling Google price and availability), and a [terms page](https://www.naomiorganizing.com/terms-and-conditions) with her no-refund policy. Every feed value must already be on that page.

**2. Use the seller's Merchant Center account.** The verification tag belongs to the login that made it. I first made the tag in my own account and claimed her site there; it had to be claimed again from hers.

**3. Claim the website once.** Google allows one claim per URL. Google mailed me: "Any data feeds submitted to your Google Merchant Center account that link to pages under the above URL will be automatically disapproved." Correct: her account holds the claim.

**4. Set shipping and returns.** [Free listings](https://support.google.com/merchants/answer/9199328) in the US require shipping settings and a recommended return policy. For a digital course: United States, free, zero days, returns not accepted, linking the terms page. Check the account name in the top right before every step.

**5. Serve the feed from the site.** "Add products from a file" takes a link and fetches it daily. The site serves it from the course page's own data, so the two cannot disagree. The feed is a two-line tab-separated file (description shortened):

```text
id	title	description	link	image_link	availability	price	condition	brand	identifier_exists	shipping
closet-course-27	The Closet That Stays Organized	Find any outfit fast, get dressed with confidence, …	https://www.naomiorganizing.com/courses	https://www.naomiorganizing.com/images/course-closet-that-stays-organized-1600.jpg	in_stock	27.00 USD	new	Naomi Organizing	no	US::Digital delivery:0.00 USD
```

A course has no barcode, so `identifier_exists` is `no`.

**6. Wait for review before telling anyone.** The feed was fetched on 27 November: one product, $27.00, in stock, Under review.

## Is a course even allowed on Google Shopping?

Google does not say. Its [unsupported content](https://support.google.com/merchants/answer/6150006) page bans services: "Labor, time, effort, expertise, or actions, which do not result in ownership of a tangible product are not allowed". No Google page names online courses either way, and Wix tells its sellers "Digital and subscription products cannot be sold in Google Shopping", so disapproval is possible. If it happens, a Business Profile product is still a Google surface for a local business.

## Where it stands

The course is Under review; the return-policy review can take up to 10 days. I will say it shows only when a screenshot proves it.

## What's next

Part 8: the same course in ChatGPT, through OpenAI's Business Hub and identity verification.

## References

- Google, "It's now free to sell on Google": https://blog.google/products/shopping/its-now-free-to-sell-on-google
- Smarty Marketing, Google vs ChatGPT shopping survey: https://www.smarty.marketing/google-vs-chatgpt-shopping-decisions/
- Google, free listings: https://support.google.com/merchants/answer/9199328
- Google, unsupported content: https://support.google.com/merchants/answer/6150006
- Shopify requirements: https://help.shopify.com/en/manual/online-sales-channels/google/requirements
- Shopify App Store: https://apps.shopify.com/google
- WooCommerce: https://woocommerce.com/document/google-listings-and-ads/
- Squarespace: https://www.squarespace.com/blog/how-to-sell-on-google
- Wix: https://support.wix.com/en/article/wix-stores-adding-and-setting-up-google-shopping
- BigCommerce: https://www.bigcommerce.com/press/releases/bigcommerce-launches-ads-and-listings-on-google-giving-merchants-a-one-stop-shop-to-list-and-sync-products-for-free/
- Etsy: https://community.etsy.com/forum/announcements-290/topic/now-shoppers-can-find-and-purchase-etsy-listings-directly-on-google-22456/
- OpenAI, Powering product discovery in ChatGPT (24 March 2026): https://openai.com/index/powering-product-discovery-in-chatgpt/
- OpenAI Help, Shopping from Shopify merchants in ChatGPT: https://help.openai.com/en/articles/20001241-shopping-from-shopify-merchants-in-chatgpt
- OpenAI, Buy it in ChatGPT (29 September 2025): https://openai.com/index/buy-it-in-chatgpt/
- OpenAI, submit product feeds: https://developers.openai.com/commerce/guides/submit-product-feeds
- Shopify, Agentic Storefronts (24 March 2026): https://www.shopify.com/news/agentic-commerce-momentum
