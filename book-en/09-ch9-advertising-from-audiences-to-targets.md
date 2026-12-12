# Chapter 9: Advertising: From "Selecting an Audience" to "Giving a Target"

Advertising used to mean nailing the audience precisely: pick the region, pick the age, pick the interests, pick the keywords — the finer your targeting, the better your economics. Now the platform has taken this step back — you give it a target and a budget, and it goes off into the big pool to find people itself. Audience targeting is turning from your job into the system's job.

Customers are still pushed along by the feed; only the way you buy has changed. So this chapter gives you 6 methods, switching from "picking audiences" to "giving targets".

---

## Method 1: Change "selecting an audience" into "giving a target"

**What to do**: Stop fine-tuning targeting; give the system a target cost per conversion and let it find people on its own.

**How**

1. First pick one conversion event in the account that **can report back reliably** — an order, a lead capture, or an add on WeCom (Chinese: 企微); pick one, do not hang five on at once. This one is what the system needs to learn; hang too many and it does not know what to learn toward.
2. Set the target cost per conversion near your historical cost. Read this number as "I want people at roughly this price point"; it is not a "cheaper is always better" knob.
3. Give the system a learning period, and during it do not repeatedly change the bidding strategy. With too few conversion samples on hand, the system cannot tell who your people are, and the more often you change things now, the less it learns.
4. Change only one thing at a time: either the budget or the target cost, never both on the same day. After a change, watch for a sufficient stretch of time before judging.
5. Test the bidding strategy and the creative separately. Strategy is "whom to find"; creative is "what words to find them with"; change the two together and even when a result comes you cannot tell which one earned it.

**Example**: Baidu's (Chinese: 百度) official help pages describe oCPC's use very plainly — set a target cost per conversion, and the system optimizes toward that cost [official]. Ocean Engine's (Chinese: 巨量引擎) official product manual describes automated delivery as "pooling human delivery experience and system optimization capability to cover the entire delivery chain" [official]. As for the learning period, that Ocean Engine scaling material explains it in detail: at the start of a campaign the system has little conversion data on hand, so it can only try users in large numbers to feel its way; accumulate enough and it moves into stable delivery, fall short and the exploration fails [vendor claim]. **This passage directly explains why "it just will not run when you first turn it on" is normal.** Automation goes further on another platform: Meta is testing a format where the advertiser supplies only a product URL and a budget and AI generates the whole ad set, and on the facts already landed it reports Advantage+ delivering average ROAS 22% higher than manually managed campaigns, with more than 4 million advertisers using its generative tools (1 million six months earlier) [vendor claim]. Once targeting, creative, placements and budget allocation are all taken over by the system, the advertiser is left with two things: pointing it at the right link, and treating budget as test ammunition rather than a promise.

The scale of automation can be quantified too: on Meta's Q2 2026 earnings call, Advantage+ reached a $75 billion annual revenue run rate and more than 9 million small businesses used at least one of its generative AI creative tools; the same roundup cites Motion's analysis of $1.3 billion in spend, in which only about 5% of ads became “winners” and about half barely received any spend [third-party verified]. The two numbers only read correctly together: the system has taken over allocation, and allocation is extremely concentrated — so the outcome of a campaign moves upstream to the supply side of creative and data.

Platform-reported automation gains deserve the same reading: across Meta's 15 A/B tests, Advantage+ shopping campaigns cut cost per purchase by an average of 12% against advertisers' existing practice, and Advantage+ lead campaigns cut cost per lead by 14% versus advertisers not using it; Google reports that accounts using Performance Max see 13% more incremental conversions on average, and that AI Max for Search typically adds 14% more conversions or conversion value, with more than 70% of that coming from campaigns that previously ran exact and phrase match only, at a lift of about 27% [vendor claim: roundup of platform-published numbers]. The comparison designs differ — same-account A/B tests, used-versus-unused averages, single-brand cases, internal aggregation — and successful cases are likelier to be published, so treat them as hypotheses to test rather than estimates of what you will achieve [third-party verified: compiler's own caveat].

The shift in entry points shows up first in the platform's own accounts. On Google's Q3 2026 earnings call, SVP and Chief Business Officer Philipp Schindler first attributed the slowdown to currency, then added that strong growth in AI Mode queries had an impact because of the lower monetization in AI Mode; separately, Shivani Mohan, Google's Vice President of Data Science and User Experience Research for Search, said on the company's own podcast that many AI Mode queries are upper-funnel and that the majority are incremental [third-party verified: earnings call and podcast quotes]. Read together, what an advertiser can take away is this: each query on the answer page monetizes less, so the platform will lean harder on automation and more ad slots to make up the difference. A new entry point is not a cheaper entry point; do not build a budget assumption on "it just launched, so it must be cheap".

**Pitfalls**: Squeezing the target cost clearly below the historical value. The lower you set the target, the most common outcome is that volume simply will not run — you think you are saving money, but you are actually tying the system's hands.

## Method 2: Give the system a direction; do not expect it to fence people in

**What to do**: Use a seed list or audience signals to tell the system which direction to search in, while knowing clearly that it is only a hint.

**How**

1. Hand over the people who most resemble your customers: your existing closed-customer list, high-intent visitors, and people who added you on WeCom but did not order. These three resemble customers to different degrees; submit them separately and look at them separately.
2. Give an asset group only one clearly themed seed. Cramming industry terms, competitor terms, and behavioral audiences all into one group points in no direction at all.
3. Once a week, look at the audience the system actually ran to and compare it with your seed. If it drifted, change the seed rather than going back to add targeting and weld the opening shut.
4. Reserve a small slice of budget to run a "no seed" control group. Without this control, you can never say whether the seed did the work or the system would have found these people anyway.

**Example**: The Google Ads API documentation says in so many words: the audience signal in Performance Max (Asset Group Signal) is a "hint" to the system about user intent and preferences, used to "find new customer segments you might not have anticipated", and it is not itself hard targeting [official]. The documentation also explains that one asset group can carry multiple signals, but each must be added separately [official]. The target is being treated by the system as the price you will pay: Google Ads' official note says that from August 17, 2026, after the update to goal-based bidding, a budget-limited campaign that has been beating its stated target will converge toward that target when budget is added — the official example is a target CPA of $10 with recent actual CPA of about $5, where the campaign will now deliver closer to a $10 actual CPA, and holding $5 requires you to lower the target yourself [official]. The other side of the same shift is a new surface: OpenAI's official page records the ChatGPT ads pilot — starting in the U.S. on February 9, 2026 for logged-in adult users on the Free and Go tiers, with Plus, Pro, Business, Enterprise and Education tiers ad-free, and on May 7 announcing expansion to the United Kingdom, Mexico, Brazil, Japan and South Korea, repeatedly stressing that ads do not change answers and that conversations stay private from advertisers [official]. The conversation gateway has gone from "you can only be recommended" to "you can be recommended and there are ad slots," leaving the target and the creative as the two things you still control. Bidding is moving towards the journey: Google launched beta Journey-aware Bidding across Search, Shopping and Performance Max, optimizing against the full lead-to-sale journey rather than mainly form submissions, and extended Smart Bidding Exploration from Search to PMax and Shopping in beta — Google says advertisers already using it in Search saw 27% more unique converting users on average [third-party verified: includes official claim data]. The consolidation of creative and targeting finished at the same time: on April 15, 2026 Google announced it was upgrading Dynamic Search Ads to AI Max and taking AI Max out of beta, saying campaigns using the full feature suite — search-term matching, text customization and final URL expansion — see an average of 7% more conversions or conversion value than search-term matching alone; starting in September 2026, campaigns using DSA, automatically created assets (ACA) and campaign-level broad match will be automatically upgraded to AI Max, and a June 11 update pushed the DSA sunset and auto-upgrade to February 2027 while ACA and campaign-level broad match still upgrade in September [official].

**Pitfalls**: Setting an audience signal as if it were hard targeting, then finding the system running outside the signal and concluding "the system is disobedient". It was never designed to fence people in — **what you actually want is not to fence things in, but to avoid pointing in the wrong direction**.

## Method 3: Turn one piece of creative into a batch of creative

**What to do**: The unit of competition in delivery changes from "one good ad" to "a batch of creative the system can freely combine".

**How**

1. What you submit at one time is multiple headlines, multiple images, multiple short videos — not one set polished to perfection.
2. Creative and landing page must say the same thing. If the headline talks low price and the landing page is a premium line, conversion will definitely collapse — this has nothing to do with how smart the system is.
3. Refresh the whole batch after a while. Creative has a lifespan; run the same batch too long and performance decays on its own — do not wait until the drop is visible to the naked eye to top it up.
4. Prepare creative according to delivery scale. That Ocean Engine material gave a rough rule of thumb: the number of ads is roughly daily spend divided by 100, and the number of creative assets roughly daily spend divided by 1000 [vendor claim]. This ratio need not be copied, but you can use it to check whether your own creative volume is obviously too low.

**Example**: The Google Ads Help Center defines Ad Strength as real-time feedback on the "relevance, quality, and diversity" of the creative, used to judge whether an asset group is "set up well and can maximize performance" [official]. Tencent Ads (Chinese: 腾讯广告), for its part, talks about automatic placements by pairing "diverse creative adaptation" with "intelligent optimization strategy" [official]. The Chinese side is merging creative production and delivery into one pipeline too: Baidu Marketing (Chinese: 百度营销) launched its Qingduo 3.0 creative agent and an upgraded smart delivery product, AIMax, at a 2026-09-09 event, plus a delivery assistant for data diagnosis and strategy output, positioned officially as a line running from creative production through delivery validation and review diagnosis back into creative iteration [third-party report of an official launch event]. On the creative-cost side the public numbers are more concrete than the word "efficiency": in a compilation of cases with disclosed figures, Klarna's AI image pipeline produced more than 1,000 marketing visuals in Q1 2024, cut image development from about six weeks to seven days and saved roughly $10 million in annual marketing cost; Monks and Hatch cut cost per purchase by 31%, lifted click-through rate by 80% and cut production cost by 97%; Novo Nordisk lifted email open rates by 24% with generated subject lines; and Lidl France generated 1.7 million localised visuals in three weeks [third-party verified: case compilation]. Read those numbers in two columns: generation cases report cost, speed and reach, optimisation cases report ROAS and click-through, and blending them overstates your creative capability [third-party verified: case compilation]. The platform's shift of weight toward creative supply has been measured directly: an analysis of 3,014 e-commerce advertisers, $834 million in ad spend and 115.7 billion impressions found median ROAS fell about 7% during Meta's global Andromeda rollout (launched December 2024, fully live in early 2026), while the best performers ran 395 live ads on average against 296 for the bottom third — a 33% gap [third-party verified: independent analysis]. It is not a simple rule that more creative means higher ROAS; the cost of the upgrade lands first on small accounts with thin libraries, and the teams that industrialized creative early did not get a smarter algorithm, they got more candidate slots.

The supply side of creative is being automated whether you ask or not: from 4 December 2026, Google turns GENERATE_IMAGE_EXTRACTION on by default for newly created Performance Max campaigns, pulling high-resolution images from the landing page for asset expansion across Search, YouTube, Display, Discover, Gmail and Maps; the new default no longer inherits the account-level Dynamic Image Extensions setting, so campaigns created while the account switch is off will still extract unless the request explicitly writes OPTED_OUT [official]. Stacked on the landing-page images and sourced videos added in October 2026, creative auditing has to move ahead of campaign build: clear the expired promo images, third-party assets and unlicensed images off the landing page first, then decide which automation switches to leave on [third-party verified].

**Pitfalls**: Thinking that writing pretty copy is enough. What the system rates is **diversity** — the same meaning phrased ten ways is still one set of creative in its eyes.

## Method 4: Feed your own list back into delivery

**What to do**: Connect your own data into delivery, then read the results back — do not just keep spending on strangers.

**How**

1. Push first-party audiences (your own list, website behavior) to the ad platform. Most cloud vendors' marketing products provide this channel; you do not have to build it yourself.
2. After pushing, separately collect the metrics for **this batch of people**: spend, impressions, CPM, clicks, CTR, and cost per click.
3. Look only at this batch's performance; do not evaluate it with whole-account averages. The whole account mixes in people the system found on its own, and with the two blended together you cannot tell whether the list is useful.
4. The list itself must iterate: feed the traits of the best-performing segment back into the seed pool for the next round, forming a loop. This step is done on a rolling basis, not once.
5. Align definitions before pushing the list. What "closed customer" means in your CRM and what "conversion" means on the platform — if the two do not line up, the numbers you read back are wrong, and the same customer may count as two people across the two sides. If the list contains people who have unsubscribed or explicitly refused marketing, remove them first.
6. Do not expect the list size to be right in one go. A small list is not necessarily useless, but with a small sample the swings are large — look at the trend, not a single day.

**Example**: The Alibaba Cloud (Chinese: 阿里云) help documentation gives the path: after an audience is pushed to the platform, you can review spend, impressions, CPM, clicks, CTR, and cost per click for a specified account, audience, and order [official].

**Pitfalls**: Pushing without reading back. Sending the list out and not looking at what comes back is handing over your customer data for free and getting no conclusion in return.

## Method 5: Label AI-generated creative

**What to do**: For AI-generated images, videos, and copy, declare their identity according to the rules before publishing.

**How**

1. Distinguish the two kinds of marking: an **explicit label** is a notice the user can see; an **implicit label** is written into the file data and is not easily perceived. Both are required — you do not choose one.
2. Add a prominent notice in an appropriate place on images; add notices on the opening frame and around playback for videos, and optionally at the end and in the middle; for virtual scenes, add one on the opening frame.
3. The marking must still be there after the creative file is downloaded, copied, or exported — it cannot hang only in the delivery backend and vanish once exported.
4. If you go through an app distribution platform (a mini program, an app listing), the review step verifies the marking materials, so prepare this in advance.

**Example**: The Measures for the Labeling of AI-Generated and Synthesized Content set out explicit-labeling requirements separately for text, audio, images, videos, and virtual scenes, and state clearly that "when functions such as download, copy, and export are provided, it shall be ensured that the file contains an explicit label meeting the requirements"; Article 7 also provides that internet application distribution platforms must verify the labeling materials during listing review. The Measures took effect on September 1, 2025 [official].

**Pitfalls**: Thinking that only face-swaps and digital humans need labeling. The rule covers "text, images, audio, video, and virtual scenes generated or synthesized using AI technology" — **the creative images you use in delivery count too**.

## Method 6: Do not misstate yourself in your ads

**What to do**: Every claim must have an internally verifiable source, and factor the cost of platform review in advance.

**How**

1. For numbers and performance claims in ads, find the source internally before writing; if you cannot find a source, delete it.
2. Run creative through the platform's pre-review and rules first; do not wait until it is rejected after going live to change it. Every platform has a creative review step, with checks as fine-grained as the proportion of text on the outer image and whether a celebrity or artist is used.
3. Keep "money spent on delivery" and "money paid for violations" in separate books. The cost of violations should not be carried by the delivery budget, or you will take risks you should not take just to "spend the budget down".
4. Keep a record when a platform rejects you: which creative, on what grounds, and how it was changed. The same type of rejection recurring means there is a systemic flaw in your creative workflow.

**Example**: Tencent Ads' official materials list the "ad creative pre-review tool" as a capability that can detect violations in images and copy, with checks including the proportion of text on the outer image and celebrity or artist use [official]. Platform bans now reach "AI search optimization" itself: the March 2026 round of Tencent Ads review rules added a prohibition — no form of GEO-related promotion or search-guidance behaviour is accepted [third-party verified: rules summary].

**Pitfalls**: Treating advertising as a free creative zone nobody polices. There is review on the platform side and labeling requirements on the regulatory side, and both are tightening.

---

## Notes for this chapter

- This chapter **cites no performance multipliers**. The multipliers that can be found in the materials (for example, "automated bidding raises spend 500% over manual bidding", "ROI exceeds the channel average by 30%") all come from vendor-selected case materials, can only be tagged [vendor claim], and cannot serve as budget assumptions — the treatment here is consistent with Chapter 2.
- Conversely, the **operational rules of thumb** in vendor materials (the learning-period mechanism, "ads ≈ daily spend/100, creative assets ≈ daily spend/1000") can be referenced, but are likewise tagged [vendor claim] — do not treat them as industry standards.
- The official entries for the three Chinese platforms (Ocean Engine, Tencent Ads, Baidu Marketing) currently have only one or two help-center pages each; the mechanisms make sense, but **there is no item-by-item source text for "how to configure a specific product"** — this is the clearest gap in this chapter.
- The original texts of China's Advertising Law and the Measures for the Administration of Internet Advertising were not obtained this round (only the Measures for the Labeling of AI-Generated and Synthesized Content), so this chapter's statements on ad identifiability reach only the platform-rule level, not the level of legal provisions.
- Method 2 cites the Google Ads API documentation, which is **a description of product mechanics, not a performance promise** — it says how the signal is used, not that using it will be cheaper.

## Sources for this chapter

[1] Baidu Marketing | How to use OCPC smart bidding | https://tg.baidu.com/m/wiki/feed/11630.html | [official]
[2] Baidu Marketing | What is OCPC | https://pd.baidu.com/Knowledge/20568.html | [official]
[3] Juliangxue | [Automated delivery] product manual | https://school.oceanengine.com/product_help/content/668400000007/115216 | [official]
[4] Ocean Engine | Introduction to new scaling products and outstanding cases (PDF, includes the learning-period definition and delivery-volume rules of thumb) | http://vos.vipstatic.com/school/wp-content/uploads/2021/08/11183442/ | [vendor claim]
[5] Tencent Ads | Help Center · Automatic placements | https://e.qq.com/ads/helpcenter/detail?cid=3160&pid=9376 | [official]
[6] Google Ads API | Asset Group Signals | https://developers.google.com/google-ads/api/performance-max/asset-group-signals | [official]
[7] Google Ads Help | About Ad Strength | https://support.google.com/google-ads/answer/9142254?hl=en | [official]
[8] Google Ads Help | Creative and asset requirements | https://support.google.com/google-ads/answer/6167118?hl=en | [official]
[9] Cyberspace Administration of China and three other departments | Measures for the Labeling of AI-Generated and Synthesized Content | issued 2025-03-14, effective 2025-09-01 | https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm | [official]
[10] People's Daily Online | Notice on issuing the Measures for the Labeling of AI-Generated and Synthesized Content (corroborating the same text) | http://politics.people.com.cn/n1/2025/0314/c1001-40439288.html | [official]
[11] Alibaba Cloud | Ocean Engine performance analysis (Quick Audience) | https://help.aliyun.com/zh/document_detail/170392.html | [official]

[12] Google Ads Help | Update to goal-based bidding (effective 2026-08-17; official example of a $10 target CPA against a $5 actual CPA) | https://support.google.com/google-ads/answer/17061251 | [official]
[13] OpenAI | Testing ads in ChatGPT (U.S. start on 2026-02-09; expansion to the United Kingdom, Mexico, Brazil, Japan and South Korea announced 2026-05-07; ads do not change answers) | https://openai.com/index/testing-ads-in-chatgpt | [official]
[14] Search Engine Journal | Google Ads introduces journey-aware bidding and new budget pacing updates (Journey-aware Bidding beta; Smart Bidding Exploration extended to PMax/Shopping, official claim of +27% unique conversions) | https://www.searchenginejournal.com/google-ads-introduces-journey-aware-bidding-and-new-budget-pacing-updates/574141/ | [third-party verified]
[15] Juxuan Network (Chinese: 巨宣网络) | Tencent Ads review rules update, March 2026 (new prohibition: any form of GEO-related promotion or search guidance) | https://m.teng-ad.com/zixun/4527.html | [third-party verified: rules summary]
[16] Google Ads official blog | We're upgrading Dynamic Search Ads to AI Max (2026-04-15 announcement, AI Max out of beta; full feature suite averages 7% more conversions/conversion value than search-term matching alone; from 2026-09 DSA/ACA/campaign-level broad match auto-upgrade; the 2026-06-11 update pushes the DSA sunset and auto-upgrade to 2027-02) | 2026-04-15 | https://blog.google/products/ads-commerce/dsa-upgrade-to-ai-max-2026 | [official]

[17] Sina Finance (relaying China.com and the CPPCC news site) | Baidu Marketing launches Qingduo 3.0 and an upgraded smart delivery product (2026-09-09 event; the Qingduo agent × AIMax × AI delivery assistant pipeline) | 2026-09-10 | https://finance.sina.com.cn/tech/roll/2026-09-10/doc-iniriaew8653276.shtml | [third-party report of an official launch event]
[18] 8frame | 7 AI Advertising Case Studies with Real Numbers (Klarna: 1,000+ AI visuals, six weeks to seven days, about $10 million saved annually; Monks × Hatch: cost per purchase −31%, click-through +80%, production cost −97%; Novo Nordisk: open rate +24%; Lidl France: 1.7 million visuals in three weeks) | https://www.8frame.co/blog/ai-advertising-case-studies-2026 | [third-party verified: case compilation]

[19] Digital Applied | Meta AI Automated Ads 2026 Marketing Guide (Advantage+ averages +22% ROAS versus manually managed campaigns; more than 4 million advertisers use its generative AI tools, up from 1 million six months earlier; Advantage+ annualised revenue about USD 60 billion; testing fully automated campaigns that take only a product URL and a budget) | 2026-01-30 | https://www.digitalapplied.com/blog/meta-ai-automated-ads-2026-marketing-guide | [vendor claim]
[20] Coupler.io (citing Meta's Q2 2026 earnings call and Motion analysis) | Facebook Ads Statistics (Advantage+ at a $75 billion annual revenue run rate; more than 9 million small businesses using generative AI creative tools; in Motion's analysis of $1.3 billion in spend only about 5% of ads became winners and about half received almost no spend) | 2026-08 | https://blog.coupler.io/facebook-ads-statistics | [third-party verified]
[21] Google Ads Developer Blog | Upcoming Changes to Image Extraction in Performance Max (from 2026-12-04 newly created campaigns default to OPTED_IN; the new default no longer inherits the account-level Dynamic Image Extensions setting; disabling requires an explicit OPTED_OUT in the request) | 2026-10 | https://ads-developers.googleblog.com/2026/10/upcoming-changes-to-image-extraction-in.html | [official]
[22] Search Engine Land | Google Ads Adds New Image and Video Sourcing Options to Performance Max (landing page images and sourced videos added in October 2026) | 2026-10 | https://searchengineland.com/google-ads-adds-new-image-and-video-sourcing-options-to-performance-max-498204 | [third-party verified]

[23] 91APP Marketing Hub | How AI Ad Delivery Differs from Before (Meta Advantage+ shopping: 15 A/B tests, 12% lower cost per purchase on average; Advantage+ leads, 14% lower cost per lead; Google Performance Max accounts +13% incremental conversions on average; AI Max for Search typically +14% conversions or conversion value, over 70% from campaigns previously running exact and phrase match only, lift about 27%; the six published comparisons use different designs and publish successful cases disproportionately) | 2026-10-20 | https://marketing.91app.com/ai-ad-buying-manual-vs-automated-results/ | [vendor claim: roundup of platform numbers]

[24] Search Engine Journal | Paid Search Is Moving Up the Funnel: Google Admits AI Mode Pays Less (Q3 2026 earnings call: SVP and Chief Business Officer Philipp Schindler said strong growth in AI Mode queries had an impact because of the lower monetization in AI Mode; Shivani Mohan, Google VP of Data Science and UX Research for Search, said on the company podcast that many AI Mode queries are upper-funnel and the majority incremental) | 2026-12 | https://www.searchenginejournal.com/paid-search-is-moving-up-the-funnel-google-admits-ai-mode-pays-less/595875/ | [third-party verified: earnings call quotes]
[25] Rapid Ads | Andromeda Meta Ads Guide (3,014 e-commerce advertisers, $834 million in spend, 115.7 billion impressions: median ROAS −7% during rollout; top performers averaged 395 live ads versus 296 for the bottom third, a 33% gap; the authors explicitly do not conclude that adding ads alone lifts performance) | 2026-09-27 | https://rapid-ads.com/blog/andromeda-meta-ads | [third-party verified: independent analysis]
