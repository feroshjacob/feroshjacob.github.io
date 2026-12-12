---
title: "Part 8: E-commerce 102: How to Add Products to ChatGPT"
date: 2026-12-12
permalink: /posts/2026/12/12/ai-search-vs-seo-part-8-e-commerce-102-how-to-add-products-to-chatgpt
categories:
  - ai-search-vs-seo
series: ai-search-vs-seo
series_order: 8
tags:
  - ai search
  - seo
  - ecommerce
  - chatgpt
  - chatgpt shopping
  - chatgpt business hub
  - product feed
  - digital products
  - small business
image: /images/ai-search-vs-seo-part-8-chatgpt-finds-the-course.png
excerpt: "How do you add a product to ChatGPT? Naomi, the seller from Part 7, did it herself for her $27 online course and shared her steps: Business Hub, a product feed, countries and currency, upload, review. Her feed was still under review when she wrote. ChatGPT already answers with the course, but its answer also cites my Part 7 article, so I cannot yet credit the feed."
---

## The short version

[Part 7](https://feroshjacob.github.io/posts/2026/11/30/ai-search-vs-seo-part-7-e-commerce-101-how-to-add-products-in-google-shopping) put one product on Google Shopping: "The Closet That Stays Organized", a $27 online course sold by [Naomi Organizing](https://www.naomiorganizing.com/courses). I mentioned that she could do the same in ChatGPT. She went ahead and did it herself, then wrote down her steps so other owners can follow. Thank you, Naomi.

You need a claimed business in ChatGPT's Business Hub, a verified identity, and a feed: a file with one line per product. The feed is short if your product page already exists: every value in it comes from that page.

## How do I add my products to ChatGPT?

These are Naomi's steps, shortened. OpenAI's [Submit product feeds](https://developers.openai.com/commerce/guides/submit-product-feeds) guide is the official version.

**1. Open Business Hub.** Sign in with your OpenAI account, find or create your business profile, and confirm the business name and website. If your business is not claimed yet, OpenAI's guide points to its [businesses in ChatGPT](https://openai.com/business/businesses-in-chatgpt/) page.

**2. Go to Products.** Choose to add products. OpenAI's guide also lists identity verification at this point, and calls it "a requirement to be able to upload your products".

**3. Prepare the feed.** A JSONL file: one product per line, written as JSON. The [product feed schema](https://developers.openai.com/commerce/specs/file-upload/products) lists nine required fields (`item_id`, `title`, `description`, `url`, `brand`, `seller_name`, `image_url`, `availability`, `price`) plus two required market fields, `target_countries` and `store_country`. The price carries its currency, as in `27.00 USD`. Here is an example for the course. I wrote it from her public course page to show the format; it is not a copy of the file Naomi uploaded:

```json
{"item_id":"closet-course-27","title":"The Closet That Stays Organized","description":"Find any outfit fast, get dressed with confidence, and put everything away just as easily.","url":"https://www.naomiorganizing.com/courses","brand":"Naomi Organizing","seller_name":"Naomi Organizing","image_url":"https://www.naomiorganizing.com/images/course-closet-that-stays-organized-1600.jpg","availability":"in_stock","price":"27.00 USD","target_countries":["US"],"store_country":"US"}
```

Every value should already be on your product page. If you did Part 7, it is mostly the same data as the Google feed.

**4. Pick countries and currency.** Choose where the product is sold and the feed's currency. One caution: the schema says "The standard OpenAI-format upload currently targets the US", so a seller abroad should check before counting on other markets.

**5. Upload.** Upload the file, follow the remaining prompts, and submit.

*(Naomi: your Business Hub screenshot goes here, cropped to remove account details.)*

**6. Wait for the review.** Business Hub told Naomi: "Your products are being checked before they can appear on your business profile. This may take a few minutes to a few hours." The file was accepted; the product still had to pass review.

**7. Verify.** Come back to Business Hub for the review status, fix any errors, and once approved, check that the price and purchase link are right.

## What did ChatGPT show?

On 12 December I asked ChatGPT what courses are available to buy, with the course's name and the business name in the question. It answered with the course: $27, an online digital course. That is one exact-name question, not a general ranking.

<p class="align-center">
  <img src="/images/ai-search-vs-seo-part-8-chatgpt-finds-the-course.png" alt="ChatGPT answers a question about Naomi Organizing courses with The Closet That Stays Organized, price $27, online digital course, and cites the Part 7 article." style="max-width: 100%; height: auto;" />
  <br><em>ChatGPT, 12 December 2026.</em>
</p>

That is not yet proof the feed worked. Naomi's review was still pending when she wrote, and ChatGPT's answer also cites my Part 7 article, which names the course and its price. ChatGPT may have read the course page or the article rather than the feed.

## Does it cost anything?

Naomi's words: "You do NOT need to purchase OpenAI API credits simply to upload a product feed through ChatGPT Business Hub. The API Platform and Business Hub serve different purposes." That is Naomi's experience. The two OpenAI pages linked above do not mention a fee, and do not say it is free.

## What's next

Naomi's review result, added to this post when it arrives.
