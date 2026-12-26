# Chapter 2: How to Get Your Product Mentioned in AI Answers

Buyers used to look for products in search engines, and what you competed for was a ranking. Now they just ask an AI: "Given our size and our budget, who should we pick?" — **what you have to do has become: appear in its answer, and not be described wrongly.**

This is not something money can buy. There is no ad slot inside an AI answer. All you have are the 10 methods below, to make the facts about you worth being written into the answer.

The first 4 are must-dos, the middle 3 are pitfalls to avoid, and the last 3 are advanced.

---

## Method 1: Ask AI 25 Questions a Month and See How It Describes You

**What to do**: Get clear on what AI says about you today — this is the starting point of every action.

**How**

1. Prepare 25 questions, mixing three kinds: category phrasings ("which companies do X"), feature phrasings ("which tools support Y"), and **conditional phrasings** ("we're 50 people, our budget is 2,000 yuan a month, we need Gantt charts and time tracking — which vendor should we pick"). The third kind is closest to a real buyer.
2. Ask at each of four entry points: Google (including AI Overviews), ChatGPT, Perplexity, and for Chinese business add Doubao or DeepSeek.
3. Each time record four things: **whether you were mentioned / what rank and whether it's accurate / who was cited / which competitors were in the same answer**.
4. Do it once on a fixed day each month, for three months.

**Example**: When we ran this test ourselves, we found that for the same question and the same model, asking twice in a row, the overlap of the recommended list was only 22%–56%; switching to another model, the overlap was only 4%–21%. **So a single test result is meaningless; you have to watch the trend month by month.** Trends have a magnitude of their own: Semrush's analysis of 230,000 prompts across 13 weekly snapshots (2025-07-14 to 2025-10-12) shows ChatGPT's citations of Reddit collapsing from about 60% of replies to about 10% in mid-September 2025, and Wikipedia from about 55% to under 20%, while Google AI Mode and Perplexity stayed roughly flat over the same weeks [third-party verified] — visibility can halve in a few weeks, so a single snapshot cannot carry a budget decision. Not everyone is even measuring: one technical-community write-up says 75% of companies have no AI visibility tracking at all [third-party verified: technical community]. Churn has a finer reading too: a report built on millions of data points says only 30% of brands stay visible from one answer to the next, and only 20% remain across five consecutive runs [vendor claim] — stability is not the default state, it is the exception for a minority of brands. Set the ruler against brand size and the ladder is explicit: an arXiv preprint tracking more than 100 brands and 100,000+ prompt responses puts global household names in about 73% of relevant AI answers on their very first tracking run, established mid-market and regional brands at about 44%, and niche or small brands at about 11% — roughly 30 percentage points per rung; about 78% of the citations it observed went to corporate websites, YouTube led among non-corporate sources, and the ranked "best-of" listicle was the most-cited content format at about 21% of all citations; sentiment is the unstable part, flipping about 6.7 times more often than whether the brand is mentioned at all [official: academic preprint]. Down at the citation level, the same kind of capture gives a different reading: 480 questions, four engines, one capture recording 16,069 citations across 7,775 distinct domains. ChatGPT cited a source in only 72 of its 480 answers, and 69 of those sit in two question types — who provides something and what it costs; on the other six types it cited nothing in any industry, while still writing answers averaging 2,303 characters. The closest engine pair, Perplexity and Google AI Overviews, overlaps at a mean per-question Jaccard of just 0.181, and when the same questions were re-asked 38 minutes later Perplexity agreed with itself at 0.900; 5,201 of the 7,775 cited domains, 67%, were cited exactly once, while sites owned by the companies that sell the thing being asked about held 54.0% of all citations [third-party verified: single capture, full dataset published]. Being cited therefore splits in two: engines prefer concrete evidence on a concrete question rather than citing the same large sites over and over.

This drift ran again in 2026, in the same direction. Long-run tracking by Peec AI shows that in March 2026 Reddit still appeared in roughly one in five ChatGPT answers; by the end of September it was one in 43. Wikipedia went from one in seven answers to one in 35 over the same months, and YouTube lost share too, though less sharply, with the space going to institutions and primary sources [third-party verified: media relaying monitoring data]. When the same prompts reshuffle their sources by an order of magnitude in six months, the lever sits in the platform's retrieval and ranking parameters rather than in your content — pinning the budget on one or two "super sources" is a bet that nobody changes the parameters.

Whether being cited counts as an asset depends on whether it is still there weeks later. PAN Communications captured 31,500 answers to executive questions across four platforms between late August and late September 2026, logging 154,944 citations across 16,503 domains. Its finding: the same B2B executive question has a 50%–60% chance of materially changing within weeks, and only 42% of the sources cited in week one were still there in week four. Retention tracks source authority — the National Institutes of Health (NIH) kept 76% of its citation positions, Deloitte 68% and SHRM 67%, while Medium held 27% and Reddit 21%; citation variance averaged 54% across nine executive personas, from 39% at the low end to 70% at the high; LinkedIn, the most-cited domain, accounted for just 5% [third-party verified: commissioned research]. The operational reading is to score "still cited several weeks running", not "cited this week".

Being cited can be split one level further. A preprint built on a public dataset separates "being seen by AI" into citation selection and citation absorption: the first is whether a source enters the retrieval layer and the citation list, the second is whether its content actually enters the body of the generated answer. Its sample is 602 controlled prompts, three engines (ChatGPT, Google AI Overview/Gemini and Perplexity), 21,143 valid search-layer citations, 23,745 citation-level feature records, 18,151 successfully fetched pages (an overall success rate of 76.44%) and 72 feature dimensions [official: academic preprint]. The descriptive result is a clear divergence: Perplexity cites the most sources per prompt on average, Google also cites broadly, ChatGPT cites fewer but shows substantially higher average citation influence among the pages it does cite; high-influence pages are longer, more modular, more semantically aligned with the answer, and more likely to contain extractable evidence such as definitions, numerical facts, comparisons and procedural steps; an important negative finding is that formatting a page as Q&A does not by itself improve absorption [official: academic preprint]. Mapped back onto the four-column table, this means "who was cited" and "whose content the answer used" have to be recorded separately: counting only the citation list turns a large set of named-but-unused pages into assets.

**Pitfalls**: Asking only "which companies do X". That measures whether you have a name, not whether you can get into the candidate set. The field most easily missed among the four is "whether it's accurate" — **not being mentioned is only absence, but being described wrongly is lying on your behalf, and you have no way to appeal.** That last clause, though, was partly rewritten by the courts in 2026: a preliminary injunction from the Regional Court of Munich on 28 May held that an AI Overview, because the model compiles the information itself and condenses it into a summary, constitutes an "independent presentation" for which the platform is responsible, so the older precedent that search engines are not liable for their results does not carry over. In that case the AI mixed information about other, genuinely dubious companies into a Munich publishing group and drew connections that appeared in none of the linked sources; the court found this impaired its commercial reputation with a risk of repetition, and enjoined the statements, with fines of up to EUR 250,000 per breach [third-party verified: full judgment, English translation]. The cost of being described wrongly is shifting from "figure it out yourself" to "a claim you can assert".

Two large 2026 samples split "being cited" one layer finer. Moz took 1,000 topics with 10 fan-out prompts each — 10,000 prompts — and captured answers in October 2026 across ChatGPT, Gemini and Google AI Mode: for the same queries, the traditional Google top 10 spans 44,024 domains, while ChatGPT, Gemini and AI Mode cite only 10,189, 12,110 and 14,427 domains respectively; brand-owned sites take 42% of all citations, and by the author's estimate even full dominance of that slice reaches only about one third of it, roughly 14% of the whole pie; AI Mode's concentration on YouTube is about 4x that of any single site on the other engines [third-party verified: vendor research]. DataForSEO analyzed 137.9M Google AI Overview answers and 27.5M ChatGPT answers: AI Overviews appeared in 5.93% of Google results in September 2024 and 61.43% by August 2026; only 0.7% of AI Overview answers carried no source link, against 27.3% of ChatGPT answers with no citation at all; finance keywords triggered AI Overviews 68.8% of the time yet ranked only eighth by citations [third-party verified: vendor research]. Put together: AI Overviews almost always cite something, but the cited positions concentrate in a few domains; in the quarter of ChatGPT answers with no link, being mentioned matters more than being linked.

Attribution of "being mentioned" got a number at the end of 2026. McKinsey and XEO360 analyzed about 2.6 million AI citations relating to 25 consumer packaged goods brands in the US and the UK and found that the brand being asked about is often not the brand getting the link: competitors' and other brands' websites accounted for 40% of citations on Gemini, 30% on ChatGPT, and 29% on Perplexity, while the brand's own website took only 1%–2% [third-party verified: institutional research]. The same material offers a counter-example: in a September 2026 test of US holiday shopping queries, Semrush found that Gemini mentioned Amazon more often than any other retailer but never cited Amazon.com, instead citing Walmart's site in 8.9%, Best Buy's in 7.1%, and Target's in 5.9%; the authors point to Amazon blocking Google-Extended — how robots.txt is written is itself a visibility decision [third-party verified: vendor research]. The table therefore has to be read in three layers: whether we were mentioned, who got the link when we were, and what AI traffic brings in. Adobe's US retail data shows AI-platform traffic earned 126% more revenue per visit than non-AI traffic on Black Friday and 103% more on Cyber Monday; Publicis Commerce and EMARKETER found 69% of AI-assisted shoppers complete purchases on a retailer's website or app and only 10% buy inside the AI platform [third-party verified: institutional survey]. The place you get cited and the place you get paid are frequently not the same, and counting only the first overstates the result.

## Method 2: Say the Whole Thing in the First Sentence

**What to do**: Let AI pull your content straight out and use it. It synthesizes from extracted paragraphs; it does not score whole pages.

**How**

1. The first sentence of every page and every section gives the conclusion directly, with no buildup.
2. Write specs, pricing logic, and applicable conditions in full — factual density beats keyword density.
3. Don't use pure client-side rendering: most AI crawlers do not execute JavaScript, so content that depends on browser rendering is, in their eyes, the same as not written.
4. Use list form more: **52% of listicle articles achieve high citation rates on ChatGPT** [third-party verified].

**Example**: Academic research on GEO tested 9 optimization methods; keyword stuffing was almost useless, and on Perplexity even performed **10% worse** than doing nothing [official]. Rankings and citations are no longer the same thing: an analysis of 863,000 search results pages puts the share of AI Overview citations drawn from Google's top-10 pages at 37.9%, down from 76.1% in an earlier round of research [third-party verified] — making the top ten does not mean making the answer. Most of what gets cited is not your own site either: an analysis of 40,000+ highly cited URLs across nearly 50 product categories found that about half of ChatGPT's citations are listicles, and 58% of those listicles are ranked lists [third-party verified] — whether you get cited depends heavily on whether you appear in lists somebody else writes. Structure is itself a measurable signal: the same AI-search report says 68.7% of pages cited in ChatGPT follow a clean heading hierarchy, 87% use a single H1 and nearly 80% include lists, and pages using three or more schema types are 13% more likely to be cited [vendor claim] — being cited is not luck, it is a set of structural features you can build. The gap between ranking and citation now has cross-industry baselines: an analysis of 45 million+ search keywords across 828 large B2B companies found that AI Overviews appear on nearly 50% of results pages where B2B brands rank, while the median enterprise B2B brand is cited in just 3% of the AI Overviews it is relevant for; the median company ranks for nearly 9,700 keywords, and roughly 4,500 of those trigger AI-generated answers — half of the search footprint is already covered by generative answers, while citations stay in the single digits [third-party verified: vendor research]. One industry shows the same shape: insurance benchmarks put AI Mode at 43.9% of the citations analysed in that sector and Perplexity at 33.6%, with AI Overviews appearing on 40.7% of insurance searches and 53.3% of those citations going to pages that never cracked Google's organic top 10; the same report notes that AI engines drive around 1.08% of all website visits, so treating AI as a traffic channel gets the objective wrong from the start [third-party verified].

**Pitfalls**: Making the page pretty but unable to yield facts. AI does not eat design; it eats sentences.

## Method 3: Publish Numbers Nobody Else Has

**What to do**: When you hold data nobody else has, that is the highest-yield move for being cited.

**How**

1. Inventory your unique numbers: product usage data, order structure, service tickets, customer surveys — anonymized, they can be published.
2. Run a small-sample customer survey once a quarter (10–20 in-depth interviews is enough), with questions picked from the ones that most often stump sales.
3. When publishing, include sample size, methodology, and time window — without these, neither AI nor readers will believe it.
4. Set aside a budget line for "data and reports": an industry-recommended split is **40% core SEO, 25% digital PR, 20% data and reports, 10% training, 5% experimentation** [third-party verified]. That last item is missing from most companies' budget sheets.

**Example**: The three best-performing methods in the GEO research — injecting statistics, injecting quotations, and citing sources — gave relative lifts of **30%–40%** [official]. What they share: **all of them require you to hold something nobody else has.**

**Pitfalls**: Repackaging an industry report and publishing it again. That is relay, not first-hand data.

## Method 4: Make the Whole Web Give One Version of the Facts

**What to do**: AI stitches its answer across sources; when the versions don't match, it decides you are "uncertain".

**How**

1. First build a single-fact sheet: full company name and abbreviation, founding date, official product name and translation, pricing definitions, order-of-magnitude of customers, certification numbers.
2. Reuse it verbatim everywhere you speak publicly: your own site, encyclopedia entries, third-party review pages, recruiting pages, product data feeds.
3. **Don't write two prices on your own site and product feed** — at the answer layer, two prices equal no price.

**Example**: Real-time data from one monitoring firm shows **51.7% of AI citations point at the brand's own website** [vendor claim]. The biggest source of citations is often yourself — provided it can be read, and the version is consistent. A different sample gives a different distribution: across more than 1,000,000 citations on ChatGPT, Perplexity, and Google AI Overviews, community platforms (Reddit, Quora and the like) take 52.5% and brand-owned domains 47.5% [third-party verified]. The two samples cover different ground and the shares differ by a few points, but both point at the same thing: your own pages are the single largest source. The same analysis found a threshold further upstream — 73% of sites block AI crawlers through robots.txt, CDN rules, or JavaScript rendering [third-party verified]. Before you can be cited, you have to survive being crawled. Who gets read repeatedly at the citation layer also has a public audit: an audit of U.S. ChatGPT citations says Wikipedia accounts for 13.15% and Reddit 11.97%, together more than a quarter of all citations; The Wall Street Journal, The New York Times, Bloomberg and the Financial Times do not appear in the top 20, the only U.S. business publication in the top 20 is Forbes (No. 18, 1.38%), and Reuters ranks No. 7 (2.27%) [third-party verified] — PR tier does not equal AI citation rank.

Counted per answer rather than per citation, the picture is colder: a GEO monitoring firm that analysed millions of answers across more than eight models found that 84% of AI responses do not cite a brand's own domain at all, and that models describe a company mainly from community platforms, review sites, competitor comparison pages and press coverage; the number of domains cited in one answer varies by engine, averaging 5.8 for Gemini and 27 for Grok [third-party verified: monitoring vendor research]. The writing itself divides labour, too: an observation of 165 of one publisher's own articles as cited in Copilot (data from Bing Webmaster Tools' AI Performance report; a 29-day window, 5.4K citations) found that named category guides written as “best X for Y” took 86% of the citations, while “X vs Y” and “alternatives to Z” comparison pages were never cited once; the top 10 pages accounted for 64% of sampled citations, and within that single site, word count, heading count, tables and FAQ blocks did not separate cited from uncited pages [third-party verified: single-site observation]. That runs against the common claim that comparison pages are citation magnets; the sample is one site, one engine and 29 days, so file it as a direction rather than a verdict. Source structure can be calibrated against a cross-engine count: among U.S. ChatGPT (browsing mode) citation events in January–February 2026, Wikipedia came first with 118,285 (13.15%), Reddit second with 107,680 (11.97%), OpenAI's own domain third (6.21%), and the only retailer in the top five was Walmart (2.90%) [third-party verified] — what explains citations is which few sites get read over and over, not how many sites mention you.

**Pitfalls**: Changing only your own site and ignoring the outdated information on third-party pages. AI reads the whole web.

## Method 5: Read Your Own Server Logs

**What to do**: No tools to buy — just look at which of your pages the AI crawlers are fetching.

**How**

1. Have a technical colleague pull the AI crawlers' access logs out separately.
2. Look at two things: which pages are being fetched often (that is the raw material of your being cited), and which pages are fetched repeatedly yet never cited (their content is substandard or unclear).
3. For the second group, change how they are written, and look at the logs again a month later.

**Example**: After Glasp optimized using the log method, daily sessions from ChatGPT rose from 500 to 19,000 [third-party verified: founder's own account].

**Pitfalls**: Buying only a third-party dashboard. It sells observation, not causation — it can tell you a ranking, not whether the money was worth it.

## Method 6: Don't Buy Reviews — the FTC Really Does Fine You

**What to do**: Rule the "buying" route out entirely, and replace it with genuine third-party evidence.

**Why**

In August 2024, the U.S. Federal Trade Commission passed a rule 5–0 making six categories of conduct unlawful: fake reviews, **AI-generated fake reviews**, paying money or goods for positive reviews, insiders writing reviews without disclosure, **company-controlled review sites falsely claiming independence**, and buying and selling accounts to inflate metrics [official].

In April 2026 the first major case landed: a brand selling children's height-growth supplements touted its results while having employees write thousands of five-star reviews, trading discounts for reviews, and using bot accounts to post software-generated comments — **it was hit with a $4 million judgment** [official].

**The key point**: in this case, **false advertising and fake reviews were fined together** — fake reviews supply "social proof" for false advertising. On AI it is exactly the same: **"buying AI mentions" and "buying reviews" are the same category of thing in the regulator's eyes.**

**Pitfalls**: Thinking you can slip through because AI can't see it. The bar for reporting is lower than you think.

## Method 7: Don't Mass-Produce Template Pages — Google Will Cut You Off Overnight

**What to do**: Make the pages you "feed to AI" read as human-written, incremental content.

**Why**

The templated pages you mass-produce on your own site will hit Google's cleanup first — and it won't notify you when it happens. In one core update in March 2026, hit sites **dropped 60%–90% in ranking overnight, lost an average of 87% of traffic, and all the impact showed within 14 days; there was no manual penalty notice, no Search Console alert, and no avenue to appeal** [third-party verified].

Google explicitly named three violating practices: **mass AI pages without editorial review** (structure repeated across thousands of variants fails), **pure template variable substitution**, and **data aggregation with no added value** (scrape data and publish it directly; "surface rewriting" with AI is not enough either) [official].

**Pitfalls**: Thinking good prose gets you off the hook. What's judged is structural repetition, not whether the sentences read well.

## Method 8: Add Three More Moves for the Chinese Market

**What to do**: The Chinese corpus is different from overseas — most of what lives in WeChat Official Accounts and inside platforms is not crawled, so far less Chinese content is readable by AI.

**How**

1. **Move the facts onto public web pages**: your own site's knowledge base, industry media, platforms that can be indexed. WeChat Official Accounts drive relationship conversion, but at the answer layer they are nearly invisible.
2. **Maintain the entries correctly**: the names, qualifications, and timelines on encyclopedias and industry directories must stay consistent with public business-registration information. In the Chinese market, duplicate names are common and entities change frequently, so being mistaken for someone else is a high-frequency problem.
3. **Work the in-platform search**: Chinese buyers often compare inside on-site search on Xiaohongshu and Douyin. Title as question, first paragraph as conclusion, and serious replies in the comments are more effective than volume.

**One more ruler**: the Measures for the Labeling of AI-Generated Synthetic Content took effect on September 1, 2025: AI-generated content must declare its identity, and platforms must verify it at upload [third-party verified]. **This is protection for people doing real work** — it shuts down the route of "mass-passing content off as human-written", and by the same token raises the relative value of content that is genuine, attributed, and checkable.

## Method 9: Don't Panic When a Platform Turns "Being Cited" Into "Being Admitted"

**What to do**: Accept that a platform will tighten its entry points at any time, so keep the assets in your own hands.

**Why**

In November 2025, OpenAI launched ChatGPT "shopping research": the user states a need, it asks follow-up questions about budget preferences, compares prices across sites, and finally gives a short candidate list — **for a merchant to get onto that list, it has to go through an allowlisting application** [official].

**How**

1. Keep the factual assets in your own hands: your own site, product data, first-party data — they can be carried to another platform (Chapter 21 covers the hedging).
2. Don't bet on a single entry point: **only 11% of domains are cited by both ChatGPT and Perplexity**; ChatGPT loves citing Wikipedia (7.8% of its citations), while Google AI Overviews and Perplexity love citing Reddit [vendor claim].

## Method 10: Vet the Vendor Before You Hire One

**What to do**: Spend half an hour screening out unreliable vendors.

**How**

1. Take the vendor's name to four AIs: "How is company X?" "What cases has X done?"
2. Ask it to give **its own visibility baseline**: under which questions it gets mentioned, how the data was collected (API or sampled from the interface), and the sample size.
3. Then ask three more things: can it give executable actions, is there a control group proving the effect, and who is accountable when things go wrong.

**Example**: One monitoring firm's own data shows that **70% of marketing agencies are not cited on AI platforms themselves** [vendor claim]. The abuse risk on the provider side has already been named in an industry document: a GEO trusted-ecosystem report from the China Artificial Intelligence Industry Development Alliance (AIIA) groups the poisoning tactics into two stages — content writing and distribution — covering forged authority endorsements, smearing competitors, malicious keyword stuffing, implicit prompt injection, coordinated matrix-account posting, and contamination of high-authority sources; its governance path is written as provider self-discipline plus whole-chain coordination, and it records that the Cyberspace Administration of China has launched a special campaign, that the alliance has issued a GEO credibility self-discipline pledge with nearly 20 companies taking part, and that the Basic Requirements for Trustworthy GEO Services has been drafted and entered pilot evaluation [official: industry alliance]. When you vet a provider, read these before the performance numbers on a case-study page. The field now has its first public sizing as well: China's narrowly defined GEO services market is estimated at RMB 4.2–4.6 billion for 2026, with the top ten providers holding only about 9.8% combined share. The white paper defines mention rate, first-recommendation rate and coverage rate as the core metrics (as opposed to impressions or post volume), lists keyword stuffing, homogenized rewriting, corpus poisoning, forged authority signals and commercial disparagement as the 2026 governance targets, and admits that its own industry pain point is "passing off POC-sized or SEO work as GEO results" [third-party verified: vendor white paper, includes self-reported data].

**Pitfalls**: Letting the vendor prove its value with a dashboard it made itself. An industry roundup in this field ranked the roundup's own author first [vendor claim] — **a leaderboard is not due diligence.**

---

## Notes for this chapter

- The "up to +40%" in the GEO research was measured in a self-built experimental environment (Google takes the top 5 sources + model generation), **not on any commercial AI search product**, and what it measured was "the relative lift of the same content after improvement". Fine as a direction, not fine as a promise.
- All the "AI traffic converts better" numbers (+42%, 25× and so on) come from vendors testing and reporting on themselves, with small samples and selection bias. **The direction is credible; the multiple cannot be used as a budget assumption.**
- On the distribution of cited sources at Chinese AI entry points, there is very little publicly checkable material — this is the thinnest part of the book; Chapter 8 handles the two sets of rules.

- The measured numbers in CAICT's Generative Engine Optimization Industry White Paper (conversion up 2.8× in AI recommendation scenarios after GEO commercialisation, decision cycles 40% shorter) exist only as media relays today; the white paper's sample size and statistical basis are not public [third-party verified: media relay]. Fine as a direction, not as a promise.

## Sources for this chapter

[1] Aggarwal et al. | GEO: Generative Engine Optimization | KDD '24 | https://arxiv.org/abs/2311.09735 | [official]
[2] Yang, K.-C. | Citation patterns in AI search answers (24,000+ conversation groups, 366,000+ citations) | arXiv:2507.05301 | https://arxiv.org/abs/2507.05301 | [official: preprint]
[3] Our own measurement 1 · multi-model candidate-set test | 2026-09-13 | `实测/实测1-候选集多模型/` | [our own measurement]
[4] Ahrefs | What Drives Brand Visibility in AI | 2025-12 | https://ahrefs.com/blog/ai-brand-visibility-correlations/ | [vendor claim]
[5] Boring Marketing | AI Visibility Statistics | 2026-09 | https://boringmarketing.com/ai-visibility-statistics | [vendor claim]
[6] Peec AI | GEO Statistics | 2026-08 | https://peec.ai/ai-search-geo-statistics | [third-party verified]
[7] eMarketer | FAQ on GEO and AEO | 2026-04 | https://www.emarketer.com/content/faq-on-geo-aeo--where-ai-search-seo-overlap-2026 | [third-party verified]
[8] FTC | Final rule banning fake reviews and testimonials | 2024-08-14 | https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials | [official]
[9] FTC | Enforcement against TruHeight ($4 million judgment) | 2026-04-13 | https://www.ftc.gov/news-events/news/press-releases/2026/04/ftc-takes-action-against-truheight-deceptive-unsubstantiated-advertising-supposed-height-enhancing | [official]
[10] Google | Search core update and spam policies | 2024-03-05 | https://blog.google/products-and-platforms/products/search/google-search-update-march-2024/ | [official]
[11] Digital Applied | Programmatic SEO After the March 2026 Core Update | 2026-03-18 | https://www.digitalapplied.com/blog/programmatic-seo-after-march-2026-surviving-scaled-content-ban | [third-party verified]
[12] OpenAI | ChatGPT shopping research (allowlisting) | 2025-11-24 | https://openai.com/index/chatgpt-shopping-research/ | [official]
[13] Leapd | Analysis of AI platform citation sources (680 million citations) | 2026-04 | https://www.leapd.ai/blog/ai-visibility/how-chatgpt-google-ai-overviews-and-perplexity-source-information-in-2026 | [vendor claim]
[14] Sean Ellis | How Glasp took ChatGPT traffic from 500 to 19,000 using server logs | https://seanellis.substack.com/p/how-glasp-grew-chatgpt-traffic-from | [third-party verified: founder's own account]
[15] Digiday | AI Overviews and publisher referral traffic | 2025-08-15 | https://digiday.com/media/google-ai-overviews-linked-to-25-drop-in-publisher-referral-traffic-new-data-shows/ | [third-party verified]
[16] China Economic Net (relaying CCTV.com) | Measures for the labeling of AI-generated synthetic content and GB 45438-2025 (effective 2025-09-01) | https://www.ce.cn/xwzx/gnsz/gdxw/202509/t20250901_2460291.shtml | [third-party verified]

[17] OtterlyAI | The AI Citations Report 2026 (1M+ citations: community platforms 52.5%, brand-owned domains 47.5%; 73% of sites block AI crawlers via robots.txt/CDN/JS rendering) | 2026-02 | https://otterly.ai/blog/the-ai-citations-report-2026 | [third-party verified]
[18] Strategi | AI Search Visibility Statistics 2026 (BrightEdge across five engines: source overlap 16%–59%, brand overlap 36%–55%; Ahrefs' 863,000 SERPs: AI Overview citations from top-10 pages 76.1% → 37.9%) | https://strategi.is/blogs/ai-search-visibility-statistics-2026-the-engines-disagree-on-sources-and-agree-on-brands | [third-party verified]
[19] China Artificial Intelligence Industry Development Alliance (AIIA) | 2026 Research Report on Building a Trustworthy Generative Engine Optimization (GEO) Ecosystem (poisoning tactics and governance path; GEO credibility self-discipline pledge with nearly 20 companies; pilot evaluation of the Basic Requirements for Trustworthy GEO Services) | https://www.sohu.com/a/1026647008_121964487 | [official: industry alliance]
[20] Semrush | Most Cited Domains in AI (230,000 prompts × 13 weeks, 100 million+ citations; ChatGPT's Reddit citations fall from about 60% to about 10%, Wikipedia from about 55% to under 20%) | 2025-11-10 | https://www.semrush.com/blog/most-cited-domains-ai/ | [third-party verified]
[21] Evertune | AI Search Statistics for GEO (40,000+ highly cited URLs: about half of ChatGPT's citations are listicles, 58% of those ranked) | 2026 | https://www.evertune.ai/resources/ai-search-statistics-for-generative-engine-optimization | [third-party verified]
[22] Tencent Cloud developer community | Rebuilding brand visibility in the AI search era (75% of companies lack AI visibility tracking) | 2026-07-10 | https://cloud.tencent.com/developer/article/2706823 | [third-party verified: technical community]
[23] Phoenix Technology (Chinese: 凤凰网科技) | 2026 White Paper on Evaluating and Selecting GEO Service Providers (China's narrow GEO market at RMB 4.2–4.6 billion in 2026, CR10 about 9.8%; mention/first-recommendation/coverage metric definitions; list of governance targets) | 2026-09-03 | https://tech.ifeng.com/c/8w7tJeNESH1 | [third-party verified: vendor white paper]
[24] Sina Finance (relaying ITHome) | CAICT's Generative Engine Optimization Industry White Paper: conversion up 2.8× in AI recommendation scenarios after GEO commercialisation, decision cycles 40% shorter | 2026-01-22 | https://finance.sina.com.cn/stock/relnews/cn/2026-01-22/doc-inhicwux4769683.shtml | [third-party verified: media relay]
[25] AirOps × Kevin Indig | The 2026 State of AI Search (only 30% of brands stay visible from one answer to the next, 20% across five consecutive runs; 68.7% of cited pages follow a clean heading hierarchy, 87% a single H1, nearly 80% include lists, 3+ schema types 13% more likely to be cited; about 48% of citations from community platforms, 85% of brand mentions from third-party pages) | 2025-12-02 | https://www.airops.com/report/the-2026-state-of-ai-search | [vendor claim]
[26] 5W PR | Citation Source Audit Q1 2026 (Wikipedia 13.15% + Reddit 11.97%, together more than a quarter of all U.S. ChatGPT citations; WSJ/NYT/Bloomberg/FT absent from the top 20; Forbes No. 18 at 1.38%, Reuters No. 7 at 2.27%; source Similarweb, about 600,000 citation events) | 2026 | https://www.prnewswire.com/news-releases/wikipedia-and-reddit-now-drive-over-25-of-chatgpt-citations-in-the-us-new-5w-research-finds--wsj-nyt-and-bloomberg-do-not-appear-in-the-top-20-302768339.html | [third-party verified]

[27] Pratyush Kumar (Ranqo) | Generative Engine Optimization at Scale: Measuring Brand Visibility Across AI Search Engines (100+ brands, 100K+ prompt responses: visibility by brand stature 73% / 44% / 11%; about 78% of citations to corporate websites; ranked best-of listicles about 21% of all citations; sentiment flips about 6.7 times more often than mention) | 2026-06-18 | https://arxiv.org/abs/2606.20065 | [official: academic preprint]

[28] Hendricks | The Answer Index, Edition 1 (one capture on 2026-09-01: 480 questions x Google AI Overviews / ChatGPT / Perplexity / Gemini; 16,069 citations across 7,775 domains; ChatGPT cited in only 72 of 480 answers, 69 of them in provider-discovery and cost questions, zero citations on the other six question types while averaging 2,303 characters; Perplexity x AI Overviews mean per-question Jaccard 0.181; self-consistency 0.900 after 38 minutes; 67% of domains cited exactly once; seller-owned sites 54.0% of all citations, healthcare 64.5% / education 27.0%) | 2026-10-04 | https://hendricks.ai/research/the-answer-index | [third-party verified: single capture, full dataset published]
[29] Walker Sands | 2026 B2B AI Search Visibility Benchmark (45M+ keywords, 828 large B2B companies, 14 technology industries; AI Overviews on nearly 50% of results pages where B2B brands rank; median company cited in only 3% of relevant AI Overviews; median company ranks for nearly 9,700 keywords, about 4,500 of which trigger AI-generated answers) | 2026 | https://www.walkersands.com/about/blog/b2b-ai-search-visibility-benchmark/ | [third-party verified: vendor research]
[30] Conductor | 2026 Insurance AI Search Benchmarks (AI Mode 43.9% of citations analysed in the sector, Perplexity 33.6%; AI Overviews on 40.7% of insurance searches, 53.3% of those citations to pages never in Google's organic top 10; AI engines drive about 1.08% of all website visits) | 2026 | https://www.conductor.com/academy/2026-insurance-ai-search-benchmarks/ | [third-party verified]
[31] Transparency Coalition | German court holds Google liable for AI hallucination (full English translation of the Regional Court of Munich preliminary injunction of 2026-05-28: an AI Overview is an "independent presentation" for which Google is responsible and does not enjoy the DSA Articles 4-6 safe harbour; fines up to EUR 250,000 per breach) | 2026-06-15 | https://www.transparencycoalition.ai/news/german-court-holds-google-liable-for-ai-hallucination-read-the-full-decision-here | [third-party verified: full judgment, English translation]
[32] AthenaHQ | How Do You Handle AI-Generated Misinformation, Hallucinations or Inaccurate Brand Mentions (84% of AI responses cite no brand-owned domain at all; domains cited per answer average 5.8 for Gemini and 27 for Grok; sample of millions of answers across 8+ models from December 2025 to March 2026 plus 500+ client conversations in Q2 2026) | 2026-08-03 | https://athenahq.ai/blog/how-do-you-handle-ai-generated-misinformation-hallucinations-or-inaccurate-brand-mentions | [third-party verified: monitoring vendor research]
[33] Obsurfable (citing Provena primary research) | Copilot Cites Category Guides, Not Comparison Pages (165 articles, 29 days, 5.4K citations; named category guides 86%, comparison pages zero; top 10 pages 64% of sampled citations; data from Bing Webmaster Tools AI Performance report) | 2026-10 | https://obsurfable.com/resources/articles/copilot-cites-category-guides-not-comparison-pages | [third-party verified: single-site observation]
[34] Similarweb AI Search | Most Cited Domains in LLMs (U.S. ChatGPT browsing mode, January–February 2026: wikipedia.org 118,285 / 13.15%, reddit.com 107,680 / 11.97%, openai.com 55,876 / 6.21%, walmart.com 26,118 / 2.90%) | 2026-04 | https://aisearch.similarweb.com/blog/most-cited-domains-llms/ | [third-party verified]

[35] Infobae (citing Peec AI's long-run tracking) | Reddit and Wikipedia lose presence among the sources cited by ChatGPT since March (March 2026 to September 2026: Reddit falls from about one in five answers to one in 43; Wikipedia from one in seven to one in 35; YouTube also loses share; the space shifts to institutions and primary sources) | 2026-10-14 | https://www.infobae.com/tecno/2026/10/14/reddit-y-wikipedia-pierden-presencia-entre-las-fuentes-citadas-por-chatgpt-desde-marzo/ | [third-party verified: media relaying monitoring data]
[36] MartechVibe (reporting PAN Communications' C-Suite Signals AI citation index) | 154,944 AI Citations Reveal a Fragmented Landscape for B2B Brands (31,500 executive-question answers across four platforms, late August to late September 2026: 50%–60% of answers change materially within weeks; only 42% of week-one sources survive to week four; NIH 76%, Deloitte 68%, SHRM 67%, Medium 27%, Reddit 21%; variance averages 54% across nine personas, 39% to 70%; LinkedIn at 5%; 16,503 domains) | 2026 | https://martechvibe.com/article/154944-ai-citations-reveal-a-fragmented-landscape-for-b2b-brands/ | [third-party verified: commissioned research]

[37] Zhang Kai, He Xinyue and Yao Jingang | From Citation Selection to Citation Absorption: A Measurement Framework for Generative Engine Optimization Across AI Search Platforms (602 controlled prompts; ChatGPT / Google AI Overview and Gemini / Perplexity; 21,143 valid search-layer citations; 23,745 citation-level feature records; 18,151 fetched pages, 76.44% success; 72 features; citation breadth and depth diverge — Perplexity cites the most per prompt, Google also broad, ChatGPT fewer but with higher average citation influence; high-influence pages are longer, more modular, more semantically aligned and likelier to hold definitions, numerical facts, comparisons or procedural steps; Q&A formatting alone does not improve absorption) | 2026 | https://ar5iv.labs.arxiv.org/html/2604.25707 | [official: academic preprint]
[38] Moz Blog | Study: The Opportunity in AI Citations (1,000 topics x 10 fan-out prompts = 10,000 prompts, captured October 2026 across ChatGPT / Gemini / Google AI Mode: 10,189 / 12,110 / 14,427 unique domains respectively, against 44,024 domains in the traditional Google top 10 for the same queries; brand-owned sites take 42% of all citations, with the author's absolute ceiling about 14% of the full pie; AI Mode's concentration on YouTube is about 4x any single site on the other engines) | 2026-12-14 | https://moz.com/blog/study-opportunity-ai-citations | [third-party verified: vendor research]
[39] DataForSEO | Who Wins Visibility in AI Search? What 165M+ Real AI Answers Reveal (137.9M Google AI Overview answers and 27.5M ChatGPT answers: AI Overviews present in 5.93% of Google results in 2024-09 rising to 61.43% by 2026-08; answers with no source link 0.7% in AI Overviews vs 27.3% in ChatGPT; finance keywords trigger AI Overviews 68.8% of the time yet rank 8th in citations) | 2026-12-15 | https://dataforseo.com/blog/who-wins-visibility-in-ai-search-what-165m-real-ai-answers-reveal | [third-party verified: vendor research]

[40] McKinsey and XEO360 (reported by EMARKETER) | Could your brand's AI visibility benefit your competitors? (about 2.6 million AI citations for 25 CPG brands in the US and UK: competitors' and other brands' sites took 40% of citations on Gemini, 30% on ChatGPT, 29% on Perplexity, brand-owned sites 1%–2%; Semrush September 2026 holiday-query test: Gemini mentioned Amazon most often yet never cited Amazon.com, citing Walmart 8.9%, Best Buy 7.1%, Target 5.9%; Publicis Commerce × EMARKETER: 69% of AI-assisted shoppers complete purchases on a retailer's site or app, 10% inside the AI platform; Adobe: AI traffic earned 126% more revenue per visit on Black Friday, 103% more on Cyber Monday) | 2026-12 | https://www.emarketer.com/content/could-your-brand-s-ai-visibility-benefit-your-competitors | [third-party verified: institutional research]
