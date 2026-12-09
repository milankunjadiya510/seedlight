# Competitor research and platform recommendation

- Date: 30 November 2026
- Project: website for loose CVD laboratory-grown diamonds and gold and silver jewellery (India)
- Decided: no online payment at launch; customers enquire by WhatsApp and email
- Screenshots of each competitor: `screenshots/competitors/`

## 1. Summary

The five competitors analysed: **Limelight Diamonds, GIVA (its laboratory-grown range, Heer by GIVA), House of Quadri, Varniya and Jewelbox.**

**What all five do well**

- Every product page shows an itemised price: metal, diamonds, making charges and GST.
- Exchange and buyback terms are given as percentages, typically 100% of the diamond value on exchange and 80% on buyback.
- Customers can reach a person easily: WhatsApp, phone, store visits and, at two of them, video calls.
- House of Quadri and Varniya win searches that don't name a brand, through price guides, comparison articles and city pages. They appeared in 11 and 12 of my 14 test searches.

**Where all five fall short**

1. None has a search tool for loose laboratory-grown diamonds. House of Quadri lists 31 loose stones, with no search.
2. None shows a certificate report number, a "verify" link or a HUID on the product pages I checked.
3. All five use terms that India's diamond standard IS 19469:2025 disallows, such as "lab grown", "LGD", "real diamonds" and "eco-friendly". None puts "laboratory-grown" in its product names.
4. Their mobile pages are slow. Lighthouse performance scores ranged from 6 to 51 out of 100, and product pages weighed 6 to 43 MB.
5. Every site contradicts itself somewhere: different return periods, exchange percentages, certificate labs or phone numbers on different pages.
6. I found no silver jewellery set with laboratory-grown diamonds at any of the five.

**What this means for us:** become the specialist for CVD laboratory-grown diamonds. Every stone should be searchable, certified and verifiable, and every page should use compliant wording and load fast. An enquiry on WhatsApp or email should take one tap.

**Platform recommendation:** build the site custom, using Astro for the website and Payload CMS as the admin, hosted on Cloudflare. In Payload your staff manage products and upload stock from Excel. WordPress would work, but WordPress sites are slower on average and need constant plugin updates. The loose-diamond search would need custom code there anyway. Details in section 8.

## 2. How I chose the top 5

I compared nine Indian brands that sell laboratory-grown diamond jewellery online, using these sources:

- **Search visibility.** I ran 14 searches that don't name a brand and counted how often each brand appeared in the top 10 results. Google blocked automated searches from my server, so I used my own search tool. Treat these counts as a rough guide, not exact Google rankings.
- **Site audit.** For each brand I checked the homepage, robots.txt and sitemap: number of pages, titles, structured data and platform.
- **Market presence.** Stores, funding and brand ambassadors, from news reports.
- **Instagram.** Follower counts from third-party trackers. Instagram requires a login to view profiles, so I couldn't review their posts directly.
- **Advertising.** I used Meta's public Ad Library for active ads in India, which covers Instagram and Facebook.
- **Speed and design.** Lighthouse mobile tests and screenshots for the top five.

The 14 searches used the short form "lab grown", because that is what shoppers type:

- best lab grown diamond jewellery brands India 2026
- CVD diamond jewellery online India buy certified
- buy loose lab grown diamonds online India IGI certified
- lab grown diamond silver jewellery India brand
- lab grown diamond rings India online
- CVD diamond price in India 1 carat
- lab grown diamond earrings online India
- lab grown diamond mangalsutra online
- lab grown diamond solitaire ring price India
- lab grown diamond vs natural diamond India which is better
- what is CVD diamond
- lab grown diamond pendant for women India
- lab grown diamond store Mumbai
- IGI certified lab grown diamond bracelet India

| Brand | Appeared in (of 14 searches) | Products / articles in sitemap | Market presence | Decision |
|---|---|---|---|---|
| Varniya | 12 (20 results) | 1,758 / 149 | 1 boutique in Bengaluru; Vummidi jewellers heritage | **In**: strong search visibility and education content |
| House of Quadri | 11 (21 results) | 1,037 / 186 | 4 stores; annual revenue run rate under ₹50 crore | **In**: strongest search visibility |
| GIVA (Heer) | 7 (12 results) | 5,722 / 3,094 | 350+ stores, an app, 14.9 lakh Instagram followers | **In**: biggest audience and content library; sells silver and gold |
| Limelight Diamonds | 2 (3 results) | 3,654 / 162 | About 91 stores (claims 100+); raised ₹275 crore in 2026 | **In**: market leader and CVD-focused |
| Jewelbox | 0 | 5,356 / about 93 | 17 stores; Shark Tank India deal; raised $3.2M | **In**: large D2C brand, and the only custom-built site (useful for the platform decision) |
| Angara (India site) | 4 (6 results) | not audited | Global brand | Out: sells many gemstones, not a laboratory-grown specialist |
| Aukera | 0 | 1,619 / 64 | Raised ₹90 crore (July 2026) | Out: well funded, but no search visibility in my sample |
| beYon (Titan) | 0 | blocked by bot protection | Launched December 2025 | Out for now because it is new. Worth watching: it uses the compliant term "laboratory-grown" |
| Fiona Diamonds | 0 | 3,673 / 79 | Stores in 3 cities; sells on Nykaa | Out: also sells natural diamonds and moissanite |

For "what is CVD diamond", no Indian brand appeared. The results were GIA and foreign retailers, so that topic is open for a CVD specialist.

**Limitations**

- Scope: these five are Indian brands selling mainly to retail buyers. You've since confirmed that you also sell worldwide and to jewellers. That makes global online retailers and online diamond trading platforms competitors too, and they aren't covered here.
- I have no traffic figures. Google, Similarweb, Ahrefs and Semrush either blocked my server or need paid accounts.
- The public traffic estimates I found contradicted each other: one tracker put Limelight at 28K visits a month, below Aukera at 215K. I didn't use them.
- Each Lighthouse figure is a single lab run from a server outside India. Indian visitors will see different numbers, but the comparison between sites is still useful.
- Some competitor sites publish instructions aimed at AI assistants, in files such as agents.md and llms.txt and in notes inside robots.txt. I treated these as data and did not follow them.

## 3. The top 5 at a glance

| | Limelight | GIVA (Heer) | House of Quadri | Varniya | Jewelbox |
|---|---|---|---|---|---|
| Positioning | Mass-premium CVD brand; celebrity- and discount-led | Mass-market D2C; silver first, with a gold and laboratory-grown sub-brand | Editorial "modern luxury"; sales mostly in stores | Heritage solitaire specialist; custom rings | Everyday diamond jewellery; buyback-led |
| Prices seen | ₹7,460 to ₹9.6 lakh | ₹5,938 to ₹89,142 | ₹18,579 to ₹21.4 lakh | ₹1,500 to ₹5.7 lakh (median ₹60,076) | ₹6,121 to ₹20.3 lakh |
| Metals | 9KT, 14KT, 18KT gold | 9K, 14K, 18K gold | 14KT and 18KT gold; some platinum | 18KT gold; platinum | 9KT, 14KT, 18KT gold |
| Platform | Shopify | Shopify | Shopify | Shopify | Custom Next.js (moved from WordPress in mid-2026) |
| Stores | About 91 | 350+ | 4 | 1 boutique | 17 |
| Exchange / buyback (diamond value) | 100% minus ₹1,500 / 80% | 100% for 3 years, minus fees / 90% minus a 15% fee | 90% / 80%, capped at ₹3 lakh | 100% / 80% on the main policy page (older pages differ) | 100% / 80% (buyback on purchases up to ₹4,99,999) |
| Returns | 15 days (₹750 fee) | 15 days | 15 days (up to 5% fee) | 7, 3 or 15 days (pages disagree) | 15 days (₹2,000 fee) |
| WhatsApp on product page | Yes, generic message | No (chatbot instead) | Yes, with product name | Yes, with page link | Floating button, no message |

## 4. Competitor profiles

### 4.1 Limelight Diamonds (limelightdiamonds.com)

**Who they are.** Limelight calls itself India's largest laboratory-grown jewellery brand and has about 91 stores in 44 cities (it claims 100+). A group company grows its CVD Type IIa stones, which it sets in 9KT to 18KT gold; it sells no silver. Shilpa Shetty is its ambassador and an investor.

**Site and product page**
- The menu is organised by category. Each category has "by style", "by carat" and "by price" sub-menus.
- The homepage hero leads with a discount: 30% off the diamond value, no making charges and a free gold coin.
- The product page has:
  - 12 photos with no video, and every image lacks alt text
  - a struck-through price and a price breakdown table
  - 99 karat, colour and size variants
  - the grade ("EF VS") and the labs ("IGI . SGL"), but no report number
  - a delivery date by pincode, and a 15 to 18 working-day making time
  - a sticky "Add to bag / Buy now" bar, plus call and WhatsApp buttons

**Content and SEO**
- 162 articles on styling, festive gifting, the 4Cs and CVD, plus a CVD vs HPHT page. Posts show an author and a date.
- Problems:
  - the homepage H1 is empty
  - the rings listing page is 2.7 MB
  - there are 12 duplicate store pages starting "copy-of"
  - all 91 store pages share one title
  - test pages and job posts are in the sitemap

**Enquiry and marketing**
- WhatsApp is in the header, in a floating button, on product pages and in the footer. Store visits are booked through appointment forms.
- About 470 active Meta ads, nearly all repeating the same discount. There is also a paid membership.
- Three different phone numbers appear across the site.

**Wording.** "Lab grown" appears 261 times across 11 pages. "Real", "purest", "eco-friendly" and "sustainable" also appear, and "laboratory-grown" never does.

**Learn from:** trust promises stated as numbers, a published buyback formula, and the delivery date and nearest-store stock shown by pincode.

**Beat them on:** loose stones, certificate numbers and verification, product video, compliant wording and consistent contact details.

### 4.2 GIVA / Heer by GIVA (giva.co)

**Who they are.** GIVA calls itself India's largest D2C jewellery brand, and silver is its main line. Its Heer by GIVA range sets laboratory-grown diamonds in 9K to 18K gold: 912 products from ₹5,938 to ₹89,142. GIVA has 350+ stores, an app with 8M+ downloads and marketplace partners. Anushka Sharma fronts Heer, and Kriti Sanon joined as investor and ambassador in 2026.

**Site and product page**
- A crowded two-row menu with more than 15 items, a Silver / Gold / Demifine store switch, a coupon bar and a delivery pincode box.
- The product page has:
  - 9 photos and a video
  - a struck-through price with low-stock and countdown messages
  - a full price breakdown: gold rate × weight, diamond value, making charge, hallmarking ₹43.65, certification ₹149.50 and GST
  - size, metal and colour choices, a pincode delivery date and the nearest store's stock
  - reviews and FAQs

**Content and SEO**
- 3,094 articles across 9 blogs. 223 are about laboratory-grown diamonds and 572 are in Hindi. Articles show authors and dates.
- Problems:
  - FAQ structured data that isn't visible on the page
  - structured data says 30-day returns while the page says 15
  - the logo is used as the H1
  - all city pages share one title
  - pages carry 1.3 to 2.0 MB of HTML

**Enquiry and marketing**
- Support is a chatbot, a phone number that isn't tap-to-call, email and a ticket portal. There is no WhatsApp.
- About 670 active Meta ads, mostly coupons ("NEW15", "COMBO15", "prices crashed") and creator collaborations.
- 14.9 lakh Instagram followers.

**Wording.** "Lab grown", "lab-grown" and "Lab Diamonds". It also describes them as "cultured diamonds" that "are real diamonds" and calls them "eco-friendly". 13 of 67 sampled product titles say only "Diamond".

**Learn from:** content at scale, including Hindi; itemised costs; store stock shown on product pages.

**Beat them on:** stone grades, certificate numbers and WhatsApp, none of which GIVA offers; support that starts with a person instead of a chatbot; silver jewellery with laboratory-grown diamonds, which GIVA doesn't sell.

### 4.3 House of Quadri (houseofquadri.com)

**Who they are.** A self-funded Mumbai brand founded in 2021. It sells 14KT and 18KT gold jewellery, with IGI certificates for centre stones of 1 ct and above. Its four stores bring in about 90% of revenue. It lists 1,036 products with a median price of ₹1.37 lakh.

**Site and product page**
- An editorial look: full-width lifestyle photos, a four-item menu, a floating WhatsApp button, shop-by-shape tiles and press logos.
- The product page has:
  - 8 photos and a 1080p video
  - a detailed price breakdown: gold ₹/g, making ₹/g, centre stone ₹/ct and GST
  - a made-to-order ship date, store pickup and each store's stock
  - WhatsApp pre-filled with the product name, a video-call form, and a 27-question FAQ
- "Diamond Vault" lists 31 loose stones marked "Price on request", which hand the visitor over to WhatsApp.

**Content and SEO**
- It had the best search visibility in my sample (11 of 14). This comes from:
  - price guides and "X vs Y" articles
  - four city pages of 700 to 880 words, each with FAQs
  - carat collections such as "3 carat lab grown diamond rings"
- Its 1-carat price guide is a good model: 1,853 words with a price table, a checklist and FAQs.
- Problems:
  - guides rarely link to products
  - the homepage has 4 H1s, and the city pages have none
  - the stores have no LocalBusiness structured data
  - 44 of the 76 images on the product page I checked lack alt text
  - no new posts since September 2026

**Enquiry and marketing**
- The most complete set of contact options of the five, but seven different phone and WhatsApp numbers.
- About 110 active Meta ads built on stories, store events and creators, with no discounts in the sample.

**Wording.** "Lab grown" in titles and URLs; "real diamonds", "LGD" and "eco-friendly" in the text. Product titles say only "Diamond Ring".

**Learn from:** long-tail guides and city pages, and the "price on request → WhatsApp" flow, which suits our enquiry-only launch.

**Beat them on:** missing filters (no shape, carat or metal filter); missing certificate numbers, HUIDs and treatment disclosure; contradictory policies (15 vs 30-day returns, 80% vs 90% exchange).

### 4.4 Varniya (varniya.com)

**Who they are.** A Bengaluru brand built on the heritage of the Vummidi jewellers ("since 1900"). It focuses on customisable solitaire rings (1,102 of them) in 18KT gold and platinum, with IGI-graded stones.

**Site and product page**
- A heritage look (bottle green, serif type), a custom-design hero, a scrolling "IGI certified" strip and a floating WhatsApp button.
- Quality tiers are separate pages with a tier selector: Value (VS1, E), Best (VVS2, F) and Premium (VVS1, E).
- The product page also has:
  - carat, metal and size options
  - a price breakdown that includes insured shipping and certification
  - a WhatsApp button that pre-fills the page link
- On mobile, the floating WhatsApp button covered part of the tier selector.

**Content and SEO**
- Appeared in 12 of 14 searches. 149 articles, with bylines and "last updated" dates.
- Its guides link to matching collections, the best internal linking of the five. For example, the 1-carat guide links to the 0.9 ct collection and to the 2 ct and 3 ct guides.
- Problems:
  - store structured data on a Mumbai page, though the only store is in Bengaluru
  - 404 pages listed in the sitemap
  - ad landing pages that search engines can index
  - duplicate posts
  - product pages of about 923 KB

**Enquiry and marketing**
- WhatsApp is on every page and promises a reply in about 10 minutes. Varniya also runs ads that open a WhatsApp chat.
- Only about 7 active Meta ads, but with sharp copy that answers buyer doubts: budget, durability and resale value.

**Wording.** "Lab grown" (279 hits), "cultured" and "real". "Eco-friendly" appears in 335 product descriptions, "sustainable" in 373, and "planet friendly" also appears.

**Learn from:** guides that lead to products, clear quality tiers, WhatsApp-first selling, and ad copy that answers objections.

**Beat them on:**
- conflicting policies: 7, 3 or 15-day returns on different pages
- no loose stones, report numbers, growth method or HUID
- thin filters: no price, metal or carat filter
- confusing tier names: "Best" is the middle tier

### 4.5 Jewelbox (jewelbox.co.in)

**Who they are.** A Kolkata brand selling "everyday" diamond jewellery in 9KT to 18KT gold, with 17 stores, a Shark Tank India deal and campaigns with Vaani Kapoor. Its "Signed Diamond" engraving sets it apart.

**Technical setup.** The only custom-built site of the five: Next.js with a PHP back end. It ran WordPress with WooCommerce until at least June 2026 and had switched by August 2026. Its product page HTML is about 125 KB, against 0.9 to 1.3 MB at the Shopify competitors. Even so, its product pages weighed 17 to 43 MB in my tests because of images, video and about 1.8 MB of JavaScript.

**Site and product page**
- A clean navy-and-white design, with search, a store locator and a loyalty programme in the header.
- The best listing filters of the five: style, price, shape, carat, gender, occasion, purity, collection and design.
- The product page has a price breakdown, a stone table, coupons and a pincode check, but no reviews.
- In my mobile test, a full-screen promo video covered the product when the page loaded.

**Content and SEO**
- About 93 blog posts. The one I sampled linked to no products.
- The move from WordPress left problems:
  - duplicate product URLs, with and without an ID
  - pages that don't exist return "200 OK" instead of a 404
  - old URLs return 404, with no redirects
  - category pages are missing from the sitemap
  - the city URLs in the sitemap return 404
- It appeared in 0 of my 14 searches. The lost redirects are a likely cause (my inference).

**Enquiry and marketing**
- A floating WhatsApp button with no pre-filled message. There is no contact or booking page.
- About 45 active Meta ads, built around wedding season and a Black Friday offer of 20% off diamonds and 30% off making charges.

**Wording.** "Lab grown" appears 112 times on 16 pages, along with "LGD" and "real diamonds". The full term appears only in FAQ answers.

**Learn from:** strong filters, light server-rendered product pages and a clear buyback table.

**Lesson for our build:** a custom site can still lose search traffic if redirects, canonical tags, 404 pages and sitemaps are neglected. We will check all of these automatically before every release.

## 5. Side-by-side comparison

### 5.1 Features

| Feature | Limelight | GIVA | House of Quadri | Varniya | Jewelbox | Our site |
|---|---|---|---|---|---|---|
| Loose-diamond search | No | No | 31 stones, no search | No | No | Yes |
| Shape and carat filters | Carat only | No | No | Shape only | Yes | Yes |
| Colour, clarity and lab filters | No | No | No | No | No | Yes |
| Certificate number and verify link | No | No | No | No | No | Yes |
| HUID shown | No | No | No | No | No | Yes |
| Growth method and treatment per stone | "CVD" shown, no treatment info | No | No | No | No | Yes |
| Price breakdown | Yes | Yes | Yes | Yes | Yes | Yes |
| Product video | No | Yes | Yes | Some products | Not shown | Yes, plays on tap |
| WhatsApp message with product details | Generic text | No WhatsApp | Product name | Page link | No message | Name, stock number, options and link |
| Video consultation | No | No | Yes | Yes | No | Yes, via WhatsApp |
| Silver jewellery with laboratory-grown diamonds | No | No | No | No | No | Yes |
| Product reviews | No | Yes | No | A few | No | Later |
| Hindi content | No | Yes (572 articles) | No | No | No | Later |
| Wording that follows IS 19469:2025 | No | No | No | No | No | Yes |

### 5.2 Mobile speed

Lighthouse 13.6, mobile settings, single run on 30 November 2026.

| Site | Homepage score | Product page score | Product page LCP | Product page TBT | Product page weight |
|---|---|---|---|---|---|
| Limelight | 41 | 40 | 9.0 s | 3,794 ms | 13.5 MB |
| GIVA* | 6 | 35 | 9.7 s | 1,449 ms | 6.2 MB |
| House of Quadri | 35 | 36 | 6.4 s | 5,115 ms | 17.8 MB |
| Varniya | 37 | 51 | 3.7 s | 1,965 ms | 8.0 MB |
| Jewelbox | 40 | 38 | 14.7 s | 1,653 ms | 43.0 MB |
| **Target for our site** | 90+ | 90+ | 2.5 s or less | 200 ms or less | Under 1.5 MB before any video plays |

Notes:
- Scores are out of 100.
- **LCP** is the time until the main image or text appears; Google counts 2.5 seconds or less as good.
- **TBT** is the time scripts freeze the page.
- *GIVA sent my test, which ran from a server outside India, to checkout.giva.co, so its product-page result may differ for Indian visitors.
- Limelight's homepage transferred 93.8 MB in the test, mostly video.

### 5.3 SEO structure

| | Limelight | GIVA | House of Quadri | Varniya | Jewelbox |
|---|---|---|---|---|---|
| Platform | Shopify | Shopify | Shopify | Shopify | Custom (Next.js) |
| URLs in sitemap | 4,215 | 10,189 | 1,378 | 2,062 | 5,472 |
| Homepage H1 | Empty | Logo | Four H1s | Brand name only | Hidden |
| Product structured data | Product, ProductGroup, Offer | Product, ratings, return policy, breadcrumbs | ProductGroup, FAQ, breadcrumbs | Product, ratings, return policy, breadcrumbs | Product, AggregateOffer |
| Homepage images without alt text | 57 of 144 | 204 of 356 | 36 of 156 | 50 of 153 | 2 of 317 |
| Biggest issue found | Duplicate and test pages in sitemap | Structured data that contradicts the page | Guides don't link to products | 404s in sitemap; store data for the wrong city | Duplicate URLs; missing redirects |

### 5.4 Marketing

| | Limelight | GIVA | House of Quadri | Varniya | Jewelbox |
|---|---|---|---|---|---|
| Instagram followers | 1.3 lakh (April 2026) | 14.9 lakh (November 2026) | Not available | Not available | Not available |
| Active Meta ads in India* | About 470 | About 670 | About 110 | About 7 | About 45 |
| Main ad message | Discount and free gold coin | Coupons, "prices crashed" | Stories, store events, creators | Answers buyer doubts (budget, resale) | Wedding season, Black Friday discount |
| Ambassadors | Shilpa Shetty | Anushka Sharma, Kriti Sanon | Creators | None | Vaani Kapoor |
| Discounts shown on products | 20–33% off | Struck-through prices, 0% making charges | None | Struck-through prices on 91% of products | Coupons |

*Meta Ad Library, 30 November 2026, exact-phrase search on each brand name. The counts are approximate and include some partner and creator ads.

## 6. What we should build

### 6.1 Features for launch (enquiry only)

> Update, 1 December 2026: every stone is IGI certified, so the GIA filter and the GIA verify link below were dropped. The site names no other lab.

1. **Loose-diamond search**
   - Filters:
     - shape (with icons)
     - carat and price (sliders)
     - colour, clarity, cut, polish, symmetry and fluorescence
     - certificate lab
     - "as grown" vs "treated"
   - Sorting, a list or grid view, side-by-side comparison of up to four stones, and filter links that can be shared.
   - Stones with GIA "Premium" or "Standard" reports get their own filter, because those reports no longer give colour and clarity grades.
2. **Stone page.** Each loose stone gets its own page with:
   - a video that plays on tap and a spec table
   - the certificate image, report number and a "Verify on IGI/GIA" link
   - a line stating the growth method and any treatment
   - the price or "Price on request", similar stones and enquiry buttons
3. **Jewellery listings.** Filters for category, metal (gold karat and colour, or 925 silver), price, total carat weight, shape and ready-to-ship.
4. **Jewellery product page.** Each piece's page shows:
   - photos and video, and metal and size options
   - the price breakdown and diamond details
   - BIS hallmark details, with the HUID for ready pieces
   - making time, care notes and enquiry buttons
5. **Enquiry on every page**
   - On mobile, a bar fixed to the bottom of the screen with "WhatsApp" and "Email" buttons.
   - The message is pre-filled with the product name, stock number, chosen options and page link.
   - One phone/WhatsApp number site-wide, with business hours and a stated reply time.
   - Floating buttons must never cover content.
6. **Shortlist.** Visitors save stones and pieces without creating an account, then send the whole list in one WhatsApp message or email.
7. **Custom design request.** A short guided form (piece type, metal, budget, date needed, reference link) opens WhatsApp or email with the details filled in. Customers attach photos in the chat.
8. **Learn hub** with about 12 guides at launch (list in 6.3).
9. **Trust pages**
   - Certification and hallmarking explained.
   - Exchange and buyback, with worked examples.
   - Returns and shipping.
   - About us and your process, and the grievance officer's details.
   - The same numbers used on every page.
10. **Trade enquiries page** for jewellers buying loose stones, if you sell wholesale (decision D5 in the brief).
11. **Measurement.** Google Analytics 4 and Search Console, counting every WhatsApp and email click per product.

### 6.2 Site structure

- Home
- Laboratory-grown diamonds
  - Search
  - Shape pages (round, oval, emerald and so on)
  - Stone pages
- Jewellery
  - Gold, Silver
  - Rings, engagement rings, earrings, pendants, necklaces, bracelets, mangalsutras, nose pins
  - Collections by carat, shape, price and ready-to-ship
  - Product pages
- Custom design
- Learn (guides)
- About us: your story, and how your stones are grown, cut and certified
- Certification and hallmarking
- Policies: exchange and buyback, returns, shipping, privacy, terms, grievance officer
- Contact and FAQ
- For jewellers (trade)
- Shortlist

Example addresses:
- `/laboratory-grown-diamonds/oval/`
- `/laboratory-grown-diamonds/d-10234-oval-1-02-ct-e-vs1/`
- `/jewellery/rings/aria-solitaire-ring/`
- `/learn/what-is-a-cvd-diamond/`

### 6.3 SEO plan

**Wording vs what shoppers type**
- Shoppers type "lab grown diamond", but the standard requires "laboratory-grown diamond".
- We'll use the full term everywhere, plus "CVD", which buyers also search for.
- Ask your lawyer whether the short form may appear in explanatory text, such as a glossary entry.
- The trade-off: we may rank lower than competitors who use the short form, but we'll be the compliant choice.

**Own the CVD topic.** No Indian brand appeared for "what is CVD diamond".

**First 12 guides**
- What is a CVD laboratory-grown diamond
- CVD vs HPHT
- Laboratory-grown vs natural diamonds
- How to read an IGI report, and GIA's Premium/Standard reports
- The 4Cs
- 1-carat laboratory-grown diamond price in India (updated monthly from your own stock)
- Choosing a diamond shape
- Gold karats, the BIS hallmark and HUID explained
- Silver jewellery with laboratory-grown diamonds
- Mangalsutra guide
- Engagement ring guide
- Exchange and buyback explained

**Link every guide to the matching search or collection.** Varniya does this; House of Quadri mostly doesn't.

**Technical basics, checked automatically before every release**
- One H1 per page, and unique titles and descriptions.
- Google's "product snippet" structured data on product pages. Google's "merchant listing" type requires online checkout, so it doesn't apply to us.
- Breadcrumbs and Organization data. LocalBusiness data only for real addresses.
- Articles under real author names.
- Image alt text generated from product data.
- Sitemaps that list only live pages, 301 redirects for changed URLs, and real 404 pages.
- A wording check that flags disallowed terms.

**Sold stones** stay online for a while, marked "sold" and showing similar available stones, then leave the sitemap.

**Hindi or Gujarati versions** can come later. GIVA already has 572 Hindi articles.

### 6.4 Design direction

The competitors use three styles:
- **Discount-led mass market** (GIVA, Limelight): promo banners, celebrities and crowded menus.
- **Editorial luxury** (House of Quadri, Varniya): lifestyle photography, serif type and short menus.
- **Clean e-commerce** (Jewelbox).

I recommend editorial luxury with technical clarity:
- Large, consistent product photos and video.
- Plenty of white space and one accent colour.
- Serif headings with a clean sans-serif body.
- Spec tables and certificate images given real prominence.
- A short menu: Laboratory-grown diamonds, Jewellery, Custom design, Learn, About, Contact.

Avoid:
- discount-led hero banners
- coupon pop-ups
- full-screen autoplay videos
- countdown timers, which can also count as a misleading design trick under India's dark-patterns guidelines
- floating buttons that cover content

### 6.5 Marketing approach

- **Instagram:** Reels of each stone under magnification and in 360°, certificates verified on screen, your growing, cutting or making process, and styling. Link posts to the stone or product page. Collaborate with creators, as House of Quadri does.
- **Ads:** Instagram and Facebook ads that open a WhatsApp chat, as Varniya runs, plus Google Search ads on high-intent searches.
- **Not available without online checkout:** Google Shopping ads and free product listings. Google's Merchant Center doesn't accept sites that only take quote requests. If you have a showroom, Google's local inventory listings and a Google Business Profile are open to you.
- **Positioning:** don't lead with discounts, because Limelight, GIVA and Jewelbox already compete that way. Lead with transparency and specialisation. Answer buyers' doubts (resale value, durability, how to verify a certificate) the way Varniya's ads do.
- **WhatsApp:** use the WhatsApp Business app with its catalogue, quick replies and labels. Send broadcasts only to people who agreed to receive them, as India's data protection law (DPDP) requires.

## 7. Questions that affect the build

These are in the brief's decision list. The ones that matter most for this plan:

- **D1:** Do you sell only in India?
- **D4:** About how many loose stones will you list, and in what format is your stock list?
- **D5:** Do you sell wholesale to jewellers?
- **D13:** Do you have a showroom customers can visit? This decides local SEO and the Google Business Profile.
- **D14:** Do you grow or cut the stones yourselves? If so, it is your strongest trust story.
- **D15:** How large is your silver range with laboratory-grown diamonds? No top-five competitor sells this, so it could lead your marketing.

## 8. Platform: WordPress or a custom build?

### 8.1 Evidence

**Real-user speed by platform.** Share of mobile sites passing all Core Web Vitals (HTTP Archive, October 2026):

| Platform | Mobile pass rate | Sites measured |
|---|---|---|
| Shopify | 76.5% | 450,878 |
| Astro | 72.2% | 53,101 |
| WordPress | 49.0% | 2,513,839 |
| WooCommerce | 40.6% | 522,207 |
| Next.js | 37.2% | 414,664 |

These rates cover all sites on each platform, so they show typical results, not the best possible. Google states that its ranking systems use Core Web Vitals.

**WordPress security.** Figures from Patchstack's report of February 2026, covering 2025:
- There were 11,334 new WordPress vulnerabilities, 42% more than in 2024.
- 91% were in plugins and 9% in themes; WordPress core had only 6.
- 46% had no fix by the time they were made public.
- For the most heavily exploited flaws, attacks started within a weighted median of 5 hours.

**What the competitors show**
- The four Shopify stores load 81 to 185 scripts on their homepages.
- The five product pages weighed 6 to 43 MB in my tests.
- Jewelbox's move from WordPress to a custom site gave it light HTML, but broke redirects and created duplicate URLs.

### 8.2 Comparison

| | WordPress (with WooCommerce, used as a catalogue) | Custom build (Astro + Payload CMS) |
|---|---|---|
| SEO | Good with an SEO plugin, which handles titles, sitemaps and redirects by default. Quality depends on the theme and plugins. | Full control of every title, structured-data block and URL, and compliant wording built into templates. We build the sitemap, redirect and 404 checks ourselves. |
| Speed | 49% of WordPress and 41% of WooCommerce sites pass Core Web Vitals on mobile. Staying fast needs caching and strict limits on plugins and images. | 72% of Astro sites pass on mobile. Pages ship little or no JavaScript by default. |
| Scale (thousands of unique stones, daily stock changes) | Works, but filtering on many stone attributes needs paid filter plugins or a search service, and large catalogues need tuning. | Stones live in a database. The search index is built for these exact filters, and pages are served from a global network. |
| Flexibility (diamond search, certificate checks, price formula, shortlist to WhatsApp) | Possible with plugins plus custom PHP. Each plugin adds weight and risk. | Built exactly to your needs. |
| Maintenance and security | Core, theme and plugin updates every week or two, with exposure to plugin vulnerabilities (91% of the 11,334 found in 2025). | The public site exposes no login, database or plugins. The framework, admin and server still need updates, but less often and with much less exposure. |
| Staff editing | Familiar WordPress admin, and bulk CSV import through a plugin. | Admin screens shaped around your product fields, with an official plugin for Excel/CSV import and export. Page layouts are fixed templates, with no drag-and-drop builder. |
| Future (online payment, wholesale login, Hindi pages) | Plugins exist for all of these; it's the easiest path to online payment. | All possible without changing platform, but each needs developer work. |
| Running cost | Hosting in India from ₹69 to ₹599 a month on promotion (renewing at ₹289 to ₹1,599), plus paid plugin licences. | Cloudflare's free tier serves the website: unlimited static pages and 100,000 dynamic requests a day. A small server for the admin is the main cost; I'll price it when we choose the provider. |
| Time to first version | Faster with a ready-made theme. | Longer. I write all of it. |
| Who can change it later | Many WordPress freelancers in India; WordPress runs 38.3% of all websites. | Any JavaScript developer. Astro and Payload are open source and well documented. |

**Shopify**, used by four of the five competitors, has the best real-user speed record. But it is built around online checkout, which you don't need yet, and charges a monthly fee plus app fees. The competitors' Shopify stores are slow because of apps and heavy media. Reconsider Shopify only if you want full online checkout soon and can do without a custom loose-diamond search.

### 8.3 Recommendation: custom build

1. **The core feature is custom work on any platform.** It is a fast search over unique, constantly changing stones. On WordPress it would mean paid filter and import plugins plus custom code.
2. **Speed is where you can beat every competitor.** Astro sites pass Core Web Vitals far more often than WordPress or WooCommerce sites: 72%, against 49% and 41%.
3. **The public site has no login page, database or plugins.** That avoids the plugin vulnerabilities behind 91% of WordPress security issues.
4. **Compliance is enforced in code.** Product names are generated with "laboratory-grown diamond" in them, and the release check flags disallowed words.
5. **Later additions fit the same setup.** Online payment (for example Razorpay), a wholesale login and Hindi pages can be added without changing platform.

**Proposed setup**

| Part | Choice | Why |
|---|---|---|
| Website | Astro 7 | Builds plain HTML pages with very little JavaScript. Interactive parts (filters, shortlist, video) load only where needed. Astro's team joined Cloudflare in January 2026. |
| Styling | Tailwind CSS | Consistent design and small style files |
| Admin and database | Payload CMS (open source, MIT licence) with PostgreSQL | Admin screens shaped around your product fields, an official Excel/CSV import plugin for stock files, and separate roles for staff |
| Images and video | Stored in the admin and delivered resized, in modern formats, through Cloudflare. Videos load only when tapped. | Keeps product pages light |
| Hosting | Cloudflare for the website; a small cloud server in India for the admin and database, with daily backups | The free tier covers the website; only the admin server costs money |
| Enquiries | `wa.me` and `mailto` links with pre-filled product details, with clicks tracked in Google Analytics 4 | Needs no server and no WhatsApp Business API |
| Release checks | Speed budget, broken links, redirects, structured data and a disallowed-words check | Prevents the problems found at Jewelbox and the others |

If you'd rather not run any server, Sanity is a hosted alternative for the admin. It is free to start and costs $15 per user per month on paid plans, but the free plan caps the number of documents.

### 8.4 When WordPress would be the better choice

- You want staff to change page layouts themselves with a drag-and-drop builder.
- You plan to hand the site to a local WordPress freelancer or agency.
- The catalogue stays small (a few hundred pieces) and you drop the loose-diamond search.
- You want online payment very soon with minimal development.

In that case, use WordPress with WooCommerce in catalogue mode, a lightweight theme, an SEO plugin, managed hosting with caching, and a strict limit on plugins.

### 8.5 Risks of the custom build

| Risk | How we handle it |
|---|---|
| You depend on a developer for new features | Open-source tools and documented code in your own GitHub repository, so any JavaScript developer can take over |
| SEO basics are easy to miss in a custom build | Automated checks before every release: sitemap, redirects, 404 pages, structured data and wording |
| The admin server needs upkeep | Monthly updates, daily database backups, two-step login for staff, and an admin that isn't publicly listed |
| The first version takes longer than a WordPress theme | Launch in phases. Phase 1 is the catalogue, stone search and enquiry flow |
| Payload's hosted service doesn't take new projects (its team joined Figma in 2025) | We run it on our own server. The data is in standard PostgreSQL and can be moved |

## 9. Sources

Market and competitors:
- [Economic Times: Limelight targets 200+ stores by 2027](https://economictimes.indiatimes.com/small-biz/sme-sector/limelight-diamonds-targets-200-stores-by-2027-as-lab-grown-demand-surges/articleshow/128405785.cms)
- [ET Retail: Limelight raises ₹275 crore](https://retail.economictimes.indiatimes.com/news/apparel-fashion/jewellery/limelight-lab-grown-diamonds-raises-rs-275-crore-to-expand-manufacturing-and-retail-network/132115226)
- [ET BrandEquity: Shilpa Shetty in Limelight's campaign](https://brandequity.economictimes.indiatimes.com/news/research/advertising/shilpa-shetty-gets-real-in-limelight-lab-grown-diamonds-new-ad/123234561)
- [GIVA: about page](https://www.giva.co/pages/about-giva)
- [D2C Insider: House of Quadri's growth and store revenue share](https://pulse.d2cinsider.com/house-of-quadri-accelerates-premium-d2c-growth-with-offline-expansion-and-30-50-yoy-scale-ambition/)
- [Economic Times: Jewelbox raises $3.2 million](https://economictimes.indiatimes.com/tech/funding/lab-grown-diamond-startup-jewelbox-raises-3-2-million-from-v3-ventures-others/articleshow/120319335.cms)
- [ET BrandEquity: Jewelbox campaign with Vaani Kapoor](https://brandequity.economictimes.indiatimes.com/news/research/advertising/vaani-kapoor-sparkles-with-moms-love-and-diamonds-in-jewelbox-ad/124107972)
- [ETEntrepreneur: Aukera raises ₹90 crore](https://entrepreneur.economictimes.indiatimes.com/news/funding/aukera-secures-90-crore-funding-to-expand-lab-grown-diamond-jewelry-retail/132313310)
- [Titan: beYon goes online](https://www.titancompany.in/news/beyon-house-of-titan-goes-online)
- [Fiona Diamonds: about page](https://www.fionadiamonds.com/pages/about-us)
- Traffic estimates I didn't use: [Crustdata on Limelight](https://profiles.crustdata.com/company/limelight-lab-grown-diamonds), [Crustdata on Aukera](https://profiles.crustdata.com/company/aukera-grown-diamond-jewellery)
- Instagram follower counts: [Socialveins on GIVA](https://socialveins.com/influencer/instagram/giva.co), [Socialveins on Limelight](https://socialveins.com/influencer/instagram/limelightdiamonds)
- [Meta Ad Library](https://www.facebook.com/ads/library/) (India, active ads, searched 30 November 2026)
- Competitor sites, checked on 30 November 2026: limelightdiamonds.com, giva.co, houseofquadri.com, varniya.com, jewelbox.co.in

Standards and Google:
- [GJEPC: BIS standard IS 19469:2025](https://gjepc.org/solitaire/bis-standards-align-with-global-consumer-protection-guidelines-for-diamonds/)
- [Moneycontrol: what can be called a diamond](https://www.moneycontrol.com/news/india/buying-a-diamond-new-bis-rules-define-what-can-and-can-t-be-called-a-diamond-13781158.html)
- [GIA: descriptive terms for laboratory-grown diamonds](https://www.gia.edu/gia-news-press/new-descriptive-terminology-for-laboratory-grown-diamonds)
- [Google: page experience and Core Web Vitals](https://developers.google.com/search/docs/appearance/page-experience)
- [Google: product snippets](https://developers.google.com/search/docs/appearance/structured-data/product)
- [Google: merchant listings](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing)
- [Google Merchant Center: checkout requirement](https://support.google.com/merchants/answer/10249082?hl=en)
- [Google Merchant Center: local inventory](https://support.google.com/merchants/answer/3271956?hl=en)
- [WhatsApp: click to chat](https://faq.whatsapp.com/5913398998672934)

Platforms:
- [HTTP Archive Core Web Vitals data by technology, October 2026](https://cdn.httparchive.org/v1/cwv?technology=WordPress,WooCommerce,Shopify,Next.js,Astro&start=latest&geo=ALL&rank=ALL) (also shown in the [Tech Report](https://httparchive.org/reports/techreport/tech))
- [Patchstack: State of WordPress Security in 2026](https://patchstack.com/whitepaper/state-of-wordpress-security-in-2026/)
- [W3Techs: WordPress usage](https://w3techs.com/technologies/details/cm-wordpress)
- [Astro 7 release](https://astro.build/blog/astro-7/)
- [Cloudflare acquires Astro](https://www.businesswire.com/news/home/20260116386991/en)
- [Payload joins Figma](https://www.figma.com/blog/payload-joins-figma/)
- [Payload import/export plugin](https://payloadcms.com/docs/plugins/import-export)
- [Sanity pricing](https://www.sanity.io/pricing)
- [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/)
- [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Hostinger India WordPress hosting](https://www.hostinger.com/in/wordpress-hosting)

Content was rephrased for compliance with licensing restrictions.

## Update: reference sites reviewed on 1 December 2026

The business asked for three more sites to be reviewed as references: aimratejewels.com, udhrashexport.com and giva.co.

- **aimratejewels.com** (read): a small manufacturer site with WhatsApp "Inquire Now" buttons, men's and women's collections, best sellers and new arrivals with "New" badges, and one design offered in several metals. It shows no certificates, grades, gold or stone weights, filters, size guide or policies, and it uses terms the BIS rules ban ("lab-grown", "Real Gold").
- **udhrashexport.com** and **giva.co**: could not be read (certificate errors on the connection). Nothing from them is verified. (Udhrash Export was read in Chrome on 9 December 2026; see the update below.)

What the site took from the review: "New" badges, a New arrivals filter and a Ready to ship filter on the jewelry listing. What it did not take: any product, name, photo, price or wording. The site's catalog is original, and its terminology follows BIS IS 19469:2025.

## Update: reference screenshots reviewed on 2 December 2026

The owner shared screenshots of Cygni Jewels (home and diamond listing) and Udhrash Export (home and diamond listing).

- **Cygni Jewels:** a New York jeweler. Its diamond listing shows every filter at once: shape tiles, color, clarity and cut as buttons, carat and price sliders with number boxes, and a "Singles / Pairs" switch. It showed 0 stones ("Upcoming products"). It uses "Certified Lab Grown" and "Non-Certified Lab Grown".
- **Udhrash Export:** a Surat cutter and exporter, close to this business. Its listing has a search by stone number or report number, a grid or table switch, sliders for price and weight, a clarity slider, cards with measurements, depth and table, "Load more", a 4Cs section, and a dark call to action for custom sizes and matched pairs. Its home page has a trust strip under the hero, three paths (loose stones, jewelry, custom), a numbers section and an Instagram gallery. It uses "lab-grown".

What the site took (layout and features only): the filter panel with everything in view, the stock and report number search, the measurement line on cards, the 4Cs section under the results and a payment methods row in the footer. Details are in `site-audit.md`. No products, names, photos, prices or wording were copied.

## Update: Udhrash Export read in Chrome on 9 December 2026

The plain fetch still fails on its certificate, but the site opens in Chrome. Home, diamonds, jewelry, about and contact were reviewed.

- **Diamonds:** natural stones only, in categories (fancy color, salt and pepper, black, white, beads, cabochon, rough, unique and rare), "Certified", "Loose single" and "Loose parcel" tabs, a stone ID or GIA number search, grid and table views, shape, price, carat, color and clarity filters, price per carat and total on each card, "Load more", a 4Cs section and a "Need a specific carat, matching pair, or custom cut?" call to action.
- **Jewelry:** 274 designs with a search box, category buttons with counts, shape and metal drop-downs, sorting, and "Available in N metals" on each card. Cards have "Add to bag".
- **Site-wide:** a currency picker, a watchlist, sign-in and a cart, an Instagram gallery, a custom design process (selection, 3D CAD and wax, casting).
- **Contact:** WhatsApp, phone and email, each with what it is for (videos and report PDFs; senior directors in IST hours; written requests and proforma invoices), offices listed by city, and an FAQ.
- **Claims and wording:** "100% GIA & IGI certified", "lifetime setting warranty", "armored escrow", "4K 360° videos for all stones", "24x7", founders named with photos, "Lab Grown" in product names. A contact form showed a fixed "Message sent" reference.

What the site took (features only): a jewelry search box, counts on the category buttons, gold color choices on cards and a purpose line for each contact channel. Waiting for the business: matched pairs, proforma invoices, parcels, fancy colors, Instagram. Not taken: their claims, wording, people, cart and checkout. Details in `site-audit.md`.

## Appendix: screenshots

These are in `screenshots/competitors/`, captured on 30 November 2026:

- `limelight-home-desktop.png`, `limelight-pdp-mobile.png`
- `giva-home-desktop.png` (Heer page), `giva-pdp-mobile.png`
- `houseofquadri-home-desktop.png`, `houseofquadri-pdp-mobile.png`
- `varniya-home-desktop.png`, `varniya-pdp-mobile.png`
- `jewelbox-home-desktop.png`, `jewelbox-pdp-mobile.png`
