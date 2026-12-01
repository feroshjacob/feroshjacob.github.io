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
  <img src="/images/ai-search-vs-seo-part-7.png" alt="Illustration: six platforms support Google; only Etsy works out of the box." style="max-width: 100%; height: auto;" />
</p>

## The short version

[Part 6](https://feroshjacob.github.io/posts/2026/11/21/ai-search-vs-seo-part-6-chatgpt-helps-you-shop-claude-helps-you-build) ended on ChatGPT shopping. This is the Google side, on one product: "The Closet That Stays Organized", a $27 online course sold by [Naomi Organizing](https://www.naomiorganizing.com/courses).

You need a product page on your own domain, the seller's own Merchant Center account (separate from a Google Business Profile), a claimed website, shipping and return settings, and a feed, a file listing your products. The feed was the easy part.

## Why does Google Shopping matter for a small shop?

In 2020 Google counted "hundreds of millions of shopping searches on Google each day" ([Google, 2020](https://blog.google/products/shopping/its-now-free-to-sell-on-google)). A survey of 1,295 US consumers (page updated September 2026) found 57% start buying journeys on Google, against 29% on Amazon ([Smarty Marketing, 2026](https://www.smarty.marketing/google-vs-chatgpt-shopping-decisions/)). Free listings are on by default in most cases ([Google](https://support.google.com/merchants/answer/9199328)).

## Do the big platforms do this for you?

All six support Google, yet only Etsy works out of the box: the other five each need their own Google Merchant Center account, linked to the store. ChatGPT flips it: there, Shopify is the one that works out of the box (OpenAI: "No additional work is required from individual merchants"), Etsy appears on a 2025 OpenAI page, and the other four are not named. "Not named" means I searched OpenAI's pages and none names that platform.

| Platform | Supports Google | Works out of the box? | What else you must set up | ChatGPT | Reference |
|---|---|---|---|---|---|
| Shopify | Yes: Google & YouTube channel, "automatically syncs your products" | No | A Refund Policy and Terms of Service in the footer menu, a contact method customers can see, a payment provider; shipping rates in some countries | Yes, on by default for eligible stores: "No additional work is required from individual merchants" ([OpenAI, 2026](https://openai.com/index/powering-product-discovery-in-chatgpt/)) | [Shopify](https://help.shopify.com/en/manual/online-sales-channels/google), [requirements](https://help.shopify.com/en/manual/online-sales-channels/google/requirements), [App Store](https://apps.shopify.com/google) |
| WooCommerce | Yes: Google for WooCommerce extension | No | Install the Google for WooCommerce extension; multi-client Merchant Center accounts are not supported | Not named on any OpenAI page; not out of the box | [WooCommerce](https://woocommerce.com/document/google-listings-and-ads/) |
| Squarespace | Yes: Google Shopping integration | No | US-based stores with physical products and a shipping option only; paste Google's verification code into the site header, then verify and claim the site | Not named on any OpenAI page; not out of the box | [Squarespace](https://www.squarespace.com/blog/how-to-sell-on-google) |
| Wix | Yes: Google & YouTube dashboard | No | Product pages with no password, Terms of Service with a refund policy; "Digital and subscription products cannot be sold in Google Shopping" | Not named on any OpenAI page; not out of the box | [Wix](https://support.wix.com/en/article/wix-stores-adding-and-setting-up-google-shopping) |
| BigCommerce | Yes: Ads and Listings on Google app | No | Install the Ads and Listings on Google app; launched in 2021 for US merchants selling in USD | Not named on any OpenAI page; not out of the box | [BigCommerce](https://www.bigcommerce.com/press/releases/bigcommerce-launches-ads-and-listings-on-google-giving-merchants-a-one-stop-shop-to-list-and-sync-products-for-free/) |
| Etsy | Yes: Etsy lists its sellers' products on Google itself | Yes, for eligible US shops using Offsite Ads: "There's nothing you need to do" | Nothing | Partly: OpenAI's September 2025 page says US users can "buy directly from U.S. Etsy sellers right in chat" ([OpenAI, 2025](https://openai.com/index/buy-it-in-chatgpt/)); its 2026 pages do not name Etsy | [Etsy](https://community.etsy.com/forum/announcements-290/topic/now-shoppers-can-find-and-purchase-etsy-listings-directly-on-google-22456/) |

How many products on these platforms get listed? No platform publishes it, and Google publishes no disapproval rate. I searched their help pages and found no figure. My example, a custom site on none of them, uses a two-line feed.

## How do I add a product to Google Shopping?

**1. Build a product page on your own domain.** Her "Courses" link opened a checkout page that asked search engines not to index it and had no product data. We built `/courses`: her copy, the image, the price, a buy button, Product and Offer markup (hidden labels telling Google price and availability), and a [terms page](https://www.naomiorganizing.com/terms-and-conditions) with her no-refund policy. Every feed value must already be on that page.

**2. Use the seller's Merchant Center account.** The verification tag belongs to the login that made it. I first made the tag in my own account and claimed her site there; it had to be claimed again from hers. Check the account name, top right, before every step.

**3. Claim the website once.** Google allows one claim per URL. Google mailed me that feeds linking to the URL "will be automatically disapproved". Right outcome: the claim now sits in her account.

**4. Set shipping and returns.** [Free listings](https://support.google.com/merchants/answer/9199328) in the US require shipping settings; Google recommends adding a return policy. For the course: United States, free, zero days, returns not accepted, linking the terms page.

**5. Serve the feed from the site.** "Add products from a file" takes a link and fetches it daily. The site serves it from the course page's data, so the two cannot disagree. The two-line, tab-separated feed (description shortened):

```text
id	title	description	link	image_link	availability	price	condition	brand	identifier_exists	shipping
closet-course-27	The Closet That Stays Organized	Find any outfit fast, get dressed with confidence, …	https://www.naomiorganizing.com/courses	https://www.naomiorganizing.com/images/course-closet-that-stays-organized-1600.jpg	in_stock	27.00 USD	new	Naomi Organizing	no	US::Digital delivery:0.00 USD
```

No barcode, so `identifier_exists` is `no`.

**6. Wait for review before telling anyone.** The feed was fetched on 27 November: one product, $27.00, in stock, Under review.

## Is a course even allowed on Google Shopping?

Google does not say. Its [unsupported content](https://support.google.com/merchants/answer/6150006) page bans services: "Labor, time, effort, expertise, or actions, which do not result in ownership of a tangible product are not allowed". The same page bans eBooks, though it says that line applies to Shopping ads, not free listings. No Google page names online courses either way, and Wix tells its sellers "Digital and subscription products cannot be sold in Google Shopping", so disapproval is possible. If so, a Business Profile product remains.

## Where it stands

The course is Under review; the return-policy review can take up to 10 business days ([Google](https://developers.google.com/merchant/api/guides/online-return-policies/overview)). I will say it shows only when a screenshot proves it.

<p class="align-center">
  <img src="/images/ai-search-vs-seo-part-7-merchant-center.png" alt="Google Merchant Center product list showing one product, 'The Closet That Stays Organized', product ID closet-course-27, price $27.00, in stock, status Under review, with 'Not showing on Google: 1' above the table." style="max-width: 100%; height: auto;" />
  <br><em>Merchant Center on 27 November: one product, Under review. The account name is cropped out.</em>
</p>

## What's next

Part 8: the same course in ChatGPT, through OpenAI's Business Hub and identity verification.

## References

- Google, "It's now free to sell on Google": https://blog.google/products/shopping/its-now-free-to-sell-on-google
- Smarty Marketing, Google vs ChatGPT shopping survey: https://www.smarty.marketing/google-vs-chatgpt-shopping-decisions/
- Google, free listings: https://support.google.com/merchants/answer/9199328
- Google, unsupported content: https://support.google.com/merchants/answer/6150006
- Shopify: https://help.shopify.com/en/manual/online-sales-channels/google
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
- Google, online return policies: https://developers.google.com/merchant/api/guides/online-return-policies/overview
- OpenAI, submit product feeds: https://developers.openai.com/commerce/guides/submit-product-feeds
- Shopify, Agentic Storefronts (24 March 2026): https://www.shopify.com/news/agentic-commerce-momentum
