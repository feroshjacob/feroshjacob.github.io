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

[Part 6](https://feroshjacob.github.io/posts/2026/11/21/ai-search-vs-seo-part-6-chatgpt-helps-you-shop-claude-helps-you-build) ended on ChatGPT shopping. This is the Google side, done for real on one product: "The Closet That Stays Organized", a $27 online course sold by [Naomi Organizing](https://www.naomiorganizing.com/courses).

You need a product page on your own domain, the seller's own Merchant Center account, a website claimed once, shipping and return settings, and a feed (a small file that lists your products for Google). The feed was the easy part. The course is under review, not yet showing on Google.

## Why does Google Shopping matter for a small shop?

Back in April 2020, when it made US listings free, Google counted "hundreds of millions of shopping searches on Google each day" ([Google, 2020](https://blog.google/products/shopping/its-now-free-to-sell-on-google)). That is six years old, and Google gives no newer figure on that page. In a survey published by Smarty Marketing in 2026 of 1,295 US consumers, 57% said they start their buying journeys by searching Google, against 29% for Amazon ([Smarty Marketing, 2026](https://www.smarty.marketing/google-vs-chatgpt-shopping-decisions/)). Google says free listings are, in most cases, on by default ([Google](https://support.google.com/merchants/answer/9199328)). So the audience is there and the listing is free; the work is getting your product in front of Google correctly.

## Do the big platforms do this for you?

Mostly yes. "Not stated" means the page does not say. Two sources are older: BigCommerce's is a 2021 press release and Squarespace's a 2023 article.

| Platform | How your products get to Google | Automatic sync? | Free part | Paid part | Reference |
|---|---|---|---|---|---|
| Shopify | Google & YouTube channel from the App Store | Yes: "automatically syncs your products" | App is "Free to install" ([App Store](https://apps.shopify.com/google)); listings in the Shopping tab "for free" for eligible US stores | Ads | [Shopify](https://help.shopify.com/en/manual/online-sales-channels/google) |
| WooCommerce | Google Listings & Ads extension | Yes: updated "in real time" | Product sync "for free" (extension price not stated) | Ads, pay-per-click | [WooCommerce](https://woocommerce.com/products/google-listings-and-ads/) |
| Squarespace | Built-in Google Shopping integration | Yes: syncs "on a regular basis" | Free listings; US store, physical products | Google ad campaigns | [Squarespace](https://www.squarespace.com/blog/how-to-sell-on-google) |
| Wix | Google & YouTube dashboard; you choose which products to list | Not stated | Not stated; Wix says digital and subscription products cannot be listed | Not stated | [Wix](https://support.wix.com/en/article/wix-stores-adding-and-setting-up-google-shopping) |
| BigCommerce | Ads and Listings on Google app | Syncs products to Merchant Center | App lets merchants "add products for free" | Not stated | [BigCommerce](https://www.bigcommerce.com/press/releases/bigcommerce-launches-ads-and-listings-on-google-giving-merchants-a-one-stop-shop-to-list-and-sync-products-for-free/) |
| Etsy | Etsy lists its sellers' products on Google itself | Yes for eligible US shops that use Offsite Ads; nothing to set up: "There's nothing you need to do" | Free placements: no fee when a listing appears or sells | Paid Offsite Ads carry a fee on sales | [Etsy](https://community.etsy.com/forum/announcements-290/topic/now-shoppers-can-find-and-purchase-etsy-listings-directly-on-google-22456/) |

On every platform the listing itself is free; what you pay for is ads, and on some, the store plan. The site in my example is a custom-built site with none of these platforms behind it, so it uses a two-line feed.

## How do I add a product to Google Shopping?

**1. Build a product page on your own domain.** Her site's "Courses" menu link opened the checkout page, the only place the course existed online. That page asked search engines not to index it, had no product data, and sat on the checkout provider's address. A checkout page is not a product page. We built `/courses`: her copy, the image, the price, a buy button, Product and Offer markup (hidden labels that tell Google the price and availability), and a [terms page](https://www.naomiorganizing.com/terms-and-conditions) with her no-refund policy. Every value the feed carries (price, availability, link, image) must already be on that page; Google disapproves a mismatch.

**2. Start in the seller's Merchant Center account.** Merchant Center gives a verification tag for the site's head; on her Next.js site it is one line. The tag belongs to the Google login that made it. I got this wrong first: I made the tag in my own account and claimed her site there. Later she added me to her account, and the site had to be claimed again from hers.

**3. Claim the website once.** Google allows one claim per URL. My account lost it, and Google mailed me: "Any data feeds submitted to your Google Merchant Center account that link to pages under the above URL will be automatically disapproved." Alarming, but correct: her account holds the claim. Have the seller create the account, add you as a user, and generate the tag inside it.

**4. Set shipping and returns.** [Free listings](https://support.google.com/merchants/answer/9199328) in the US require shipping settings, and Google recommends adding a return policy. For a digital course: United States, free, zero days; returns not accepted, linking the terms page. Merchant Center then said "Your products can now show on Google." I first filled shipping in my own account and noticed the mistake from the account name shown in the top right, and redid it in hers. Check that name before every step.

**5. Serve the feed from the site.** "Add products from a file" takes a link and fetches it daily. The site serves it from the same data as the course page, so the two cannot disagree. A one-product feed is a two-line, tab-separated text file (description shortened):

```text
id	title	description	link	image_link	availability	price	condition	brand	identifier_exists	shipping
closet-course-27	The Closet That Stays Organized	Find any outfit fast, get dressed with confidence, …	https://www.naomiorganizing.com/courses	https://www.naomiorganizing.com/images/course-closet-that-stays-organized-1600.jpg	in_stock	27.00 USD	new	Naomi Organizing	no	US::Digital delivery:0.00 USD
```

A course has no barcode, so `identifier_exists` is `no`; shipping is zero. On the file screen, set the United States only (the default listed over a hundred countries), English, and feed label `US`. The hard part is the page, the policy and the account, not the file.

**6. Wait for review before telling anyone.** The feed was fetched on 27 November: one product, $27.00, in stock, image loaded, Under review. Tell the seller it is on Google Shopping only after the review passes.

## Is a course even allowed on Google Shopping?

Google does not say. Its [unsupported content](https://support.google.com/merchants/answer/6150006) page bans services: "Labor, time, effort, expertise, or actions, which do not result in ownership of a tangible product are not allowed", with streaming content as an example. No Google page names online courses either way. Wix's own help page goes further and tells its sellers "Digital and subscription products cannot be sold in Google Shopping", so disapproval is a real possibility. The page now states the length ("10 videos, about 53 minutes in total") above the buy button, so a reviewer sees the product.

If disapproved, the Product markup can still earn the organic product snippet, and a Business Profile product (title, $27, link to the page) is a sure Google surface for a local business.

## Where it stands

At the time of writing, the course is Under review; the return-policy review can take up to 10 days. I will not say it shows on Google Shopping until a screenshot proves it.

## What's next

Part 8: the same course in ChatGPT, a separate route where the owner applies through OpenAI, verifies her identity, and submits a one-row product file pointing at the same page.

## References

- Google, "It's now free to sell on Google": https://blog.google/products/shopping/its-now-free-to-sell-on-google
- Smarty Marketing, Google vs ChatGPT shopping survey: https://www.smarty.marketing/google-vs-chatgpt-shopping-decisions/
- Google, free listings: https://support.google.com/merchants/answer/9199328
- Shopify App Store: https://apps.shopify.com/google
- Shopify: https://help.shopify.com/en/manual/online-sales-channels/google
- WooCommerce: https://woocommerce.com/products/google-listings-and-ads/
- Squarespace: https://www.squarespace.com/blog/how-to-sell-on-google
- Wix: https://support.wix.com/en/article/wix-stores-adding-and-setting-up-google-shopping
- BigCommerce: https://www.bigcommerce.com/press/releases/bigcommerce-launches-ads-and-listings-on-google-giving-merchants-a-one-stop-shop-to-list-and-sync-products-for-free/
- Etsy: https://community.etsy.com/forum/announcements-290/topic/now-shoppers-can-find-and-purchase-etsy-listings-directly-on-google-22456/
