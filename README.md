**UPDATE** (February 4, 2024): This is the discussion about this project on HN: [here](https://news.ycombinator.com/item?id=39230513). Please specifically read @dang's comment regarding the core assumption of this project: [here](https://news.ycombinator.com/item?id=39231537). On a personal note, the number of Stories removed yesterday (Saturday, February 3, 2024) was the lowest ever recorded by the service. This includes 2 duplicate Stories. As a side note, **in the list always check whether a Story is a duplicate or not**: this is a very reasonable reason for removal and unfortunately I have no way of automatically determining it in the service!

# Introduction

The purpose of this project is to try to understand the type and scale of the moderation of the Hacker News Front Page.

**NOTE**: I love Hacker News. I try to read it every day. In the case of OnnxStream ([here](https://news.ycombinator.com/item?id=37752632) for example), 95% of the comments were helpful and intelligent. I also understand that moderating a site with huge traffic and where users are basically anonymous must be a very difficult task.

Returning to the purpose of this project, from what I have been able to see, the "public" (i.e. observable from the outside) moderation of the Front Page consists of two main tools: modification of the title of a Story (voluntarily or involuntarily influencing its growth in terms of rank) or directly its removal.

Regarding the first type of moderation, an excellent [site](https://hackernewstitles.netlify.app/) is already available that tracks changes to Story titles. Here instead I will focus on the second type.

For the reasons explained in the "Why?" section below, I have developed a small application that logs all the Stories that are removed from the Front Page, for personal use. I later discovered that there is no tool/website that provides this type of information and I decided to make it public here. It was a difficult decision but my rationale is: is it better to have more transparency or less transparency?

If you know of a tool/website similar to this, please let me know: I will archive this repo or set it to private.

A possible very positive outcome for this project could be to have a list similar to this, but available directly among the [HN lists](https://news.ycombinator.com/lists). Or even to notify a user when a Story is penalized on the Front Page, perhaps indicating the number of flags and/or the reason, for example.

# Why?

<details>
<summary>Feel free to skip this part or click to expand</summary>

A friend of mine posted two Stories on Hacker News related to OnnxStream (31 days apart), the first related to SDXL Turbo support and the second related to TinyLlama and Mistral 7B support.

In the case of the [first](https://news.ycombinator.com/item?id=38646969), the Story was among the first on the Front Page, until its title was changed from "Stable Diffusion Turbo on a Raspberry Pi Zero 2 generates an image in 29 minutes" to "OnnxStream: Stable Diffusion XL 1.0 Base on a Raspberry Pi Zero 2". This effectively "killed" the Story. One user pointed out that the new title didn't reflect the spirit of the Story (thanks @practice9).

In the case of the [second](https://news.ycombinator.com/item?id=38991145), the Story was in third place on the Front Page, less than an hour after the submission. In this case it was simply removed from the Front Page.

Having discovered this, perplexed, I sent an email to the moderator. @dang, who was very kind and quick in his response, explained to me that the Story had been flagged by users even without being explicitly [flagged], and that he could therefore only hypothesize the causes of the flag. His hypothesis was that (some?) users might be fed up with news related to LLMs.

While I have no reason to doubt Daniel's good faith, it's hard to believe that HN users would be tired of LLM-related news.

So I decided to develop a small console application to determine the frequency of this phenomenon (actually I was also motivated by the prospect of writing some C# code, after more than 2 years of complete abstinence). I subsequently discovered that there were no tools/websites that monitored this specific phenomenon and I therefore decided to make it public here.

</details>

# How it works

Using the [official HN API](https://github.com/HackerNews/API), the service fetches 90 Top Stories every minute and makes a comparison with the first 30 Top Stories (i.e. the Front Page) fetched the previous minute. It logs all missing Stories here. The assumption is that a Story cannot go from the top 30 to a position greater than 90 in a single minute, without having been explicitly removed. If a Story reappears on the Front Page, it is removed from this log. All Stories present in the [second-chance pool](https://news.ycombinator.com/pool) are excluded from the log. Title and URL are those from when the Story first appeared in the top 30. The number of points and comments and the rank are those from when the Story was removed from the Front Page. The ID points to the [news.social-protocols.org](https://news.social-protocols.org) page for that Story, which provides a graph of the Story's position on the Front Page over time.

# The list (updated in real time, max delay: 1 minute)

**NOTE**: always check whether a Story is a duplicate or not: this is a very reasonable reason for removal and unfortunately I have no way of automatically determining it in the service!

#### **Monday, December 14, 2026**
<!-- HN:50884989:start -->
* [50884989](https://news.social-protocols.org/stats?id=50884989) #19 18 points 10 comments -> [MIT professors envision a new university to address engineer shortage](https://www.unionleader.com/news/nation-world/mit-professors-envision-a-new-university-to-address-engineer-shortage-f1597b57)<!-- HN:50884989:end --><!-- HN:50886001:start -->
* [50886001](https://news.social-protocols.org/stats?id=50886001) #7 70 points 11 comments -> [Instagram, WhatsApp, Muse, and other Meta products down](https://www.reuters.com/technology/metas-instagram-facebook-whatsapp-down-thousands-us-users-downdetector-shows-2026-12-14/)<!-- HN:50886001:end --><!-- HN:50887789:start -->
* [50887789](https://news.social-protocols.org/stats?id=50887789) #9 4 points 0 comments -> [God Gives Sleep to His Beloved](https://jeremysarber.com/god-gives-sleep-to-his-beloved)<!-- HN:50887789:end --><!-- HN:50888817:start -->
* [50888817](https://news.social-protocols.org/stats?id=50888817) #10 5 points 0 comments -> [AI Doomer arguments are surprisingly unpersuasive](https://blog.caseyhandmer.com/2026/12/13/ai-doomer-arguments-are-surprisingly-unpersuasive-given-that-persuasion-is-a-skill-that-can-be-learned/)<!-- HN:50888817:end --><!-- HN:50888819:start -->
* [50888819](https://news.social-protocols.org/stats?id=50888819) #13 22 points 41 comments -> [AI Is Not Intelligent](https://firstthings.com/ai-is-not-intelligent/)<!-- HN:50888819:end --><!-- HN:50890645:start -->
* [50890645](https://news.social-protocols.org/stats?id=50890645) #11 5 points 0 comments -> [Show HN: I built a multiplayer RTS game using GPT-Astra 6.3](https://www.rtsonline.io/)<!-- HN:50890645:end --><!-- HN:50890670:start -->
* [50890670](https://news.social-protocols.org/stats?id=50890670) #22 6 points 2 comments -> [Docker Stud?](https://dockerstud.io/)<!-- HN:50890670:end --><!-- HN:50891618:start -->
* [50891618](https://news.social-protocols.org/stats?id=50891618) #12 7 points 1 comments -> [Politeness Is a Security Risk: Every Reply Feeds the Profiling Machine](https://smarterarticles.co.uk/politeness-is-a-security-risk-why-every-reply-feeds-the-profiling-machine)<!-- HN:50891618:end --><!-- HN:50891117:start -->
* [50891117](https://news.social-protocols.org/stats?id=50891117) #25 9 points 0 comments -> [Show HN: DevBeacon – See which AI coding agents need you, from the Mac notch](https://www.mjanssen.nl/devbeacon/)<!-- HN:50891117:end --><!-- HN:50891585:start -->
* [50891585](https://news.social-protocols.org/stats?id=50891585) #10 -> [Fable 5 distilled into Qwen4 called a "coding beast"](https://www.davidborish.com/post/fable-5-distilled-into-open-weight-qwen4-lands-on-hugging-face)<!-- HN:50891585:end --><!-- HN:50890802:start -->
* [50890802](https://news.social-protocols.org/stats?id=50890802) #23 11 points 1 comments -> [Show HN: P3dK – a 3D-printing workbench that runs in the browser](https://p3dk.com/)<!-- HN:50890802:end --><!-- HN:50896787:start -->
* [50896787](https://news.social-protocols.org/stats?id=50896787) #27 25 points 14 comments -> [Show HN: SVG that boots Linux](https://svglinux.pages.dev)<!-- HN:50896787:end --><!-- HN:50830528:start -->
* [50830528](https://news.social-protocols.org/stats?id=50830528) #25 61 points 54 comments -> [The Strange 18-Century Moral Panic over Reading Novels](https://www.openculture.com/2026/12/when-a-reading-plague-swept-across-18th-century-europe.html)<!-- HN:50830528:end --><!-- HN:50825167:start -->
* [50825167](https://news.social-protocols.org/stats?id=50825167) #28 23 points 0 comments -> [One Postgres branch after another](https://boringsql.com/posts/how-postgresql-branching/)<!-- HN:50825167:end -->
#### **Tuesday, December 15, 2026**
<!-- HN:50866993:start -->
* [50866993](https://news.social-protocols.org/stats?id=50866993) #2 79 points 32 comments -> [Why the Vulnerability Flood Is 40 Years of Willful Technical Debt](https://ieeexplore.ieee.org/document/11839121)<!-- HN:50866993:end --><!-- HN:50905945:start -->
* [50905945](https://news.social-protocols.org/stats?id=50905945) #26 88 points 48 comments -> [Beal's Conjecture has been solved by OpenAI [pdf]](https://raw.githubusercontent.com/openai/math/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf)<!-- HN:50905945:end -->
#### **Wednesday, December 16, 2026**
<!-- HN:50913309:start -->
* [50913309](https://news.social-protocols.org/stats?id=50913309) #9 7 points 0 comments -> [A Word on Generative AI](https://lowendmac.com/2026/a-word-on-generative-ai/)<!-- HN:50913309:end --><!-- HN:50915655:start -->
* [50915655](https://news.social-protocols.org/stats?id=50915655) #12 5 points 0 comments -> [ByteDance runs Seedance 2.6 video inference on $30 retired search chips](https://aivideowatch.com/guides/seedance-2-6-pricing-vs-seedance-2-5-and-happywan)<!-- HN:50915655:end --><!-- HN:50915552:start -->
* [50915552](https://news.social-protocols.org/stats?id=50915552) #21 9 points 2 comments -> [Panel Cutout Dimensions for USB, RJ45, M12, DB9 and XLR Connectors](https://mm7382.github.io/pec-ai-agent-training/connector-panel-cutouts.html)<!-- HN:50915552:end --><!-- HN:50923923:start -->
* [50923923](https://news.social-protocols.org/stats?id=50923923) #29 14 points 8 comments -> [Claude's Constitution](https://www.anthropic.com/constitution)<!-- HN:50923923:end --><!-- HN:50926329:start -->
* [50926329](https://news.social-protocols.org/stats?id=50926329) #11 51 points 11 comments -> [They're Made Out of Meat](https://web.mit.edu/people/dpolicar/writing/prose/text/thinkingMeat.html)<!-- HN:50926329:end -->
#### **Thursday, December 17, 2026**
<!-- HN:50935665:start -->
* [50935665](https://news.social-protocols.org/stats?id=50935665) #6 79 points 89 comments -> [Thailand to charge $13 entry fee](https://www.thestandard.com.hk/world/article/351499/Thailand-approves-flat-110-entry-fee-for-foreign-tourists)<!-- HN:50935665:end --><!-- HN:50938426:start -->
* [50938426](https://news.social-protocols.org/stats?id=50938426) #10 20 points 6 comments -> [Cloudflare warrant cannary last updated 2024](https://www.cloudflare.com/transparency/rss.xml)<!-- HN:50938426:end --><!-- HN:50939643:start -->
* [50939643](https://news.social-protocols.org/stats?id=50939643) #4 74 points 10 comments -> [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash)<!-- HN:50939643:end --><!-- HN:50937919:start -->
* [50937919](https://news.social-protocols.org/stats?id=50937919) #19 299 points 90 comments -> [Mistral 5 Flash and Nano](https://huggingnews.com/ai/mistral-ai-releases-mistral-5-flash-and-nano-models-with-1m-context-wind-ad8fdff7)<!-- HN:50937919:end --><!-- HN:50939470:start -->
* [50939470](https://news.social-protocols.org/stats?id=50939470) #10 74 points 3 comments -> [A newly discovered material superconducts at a record-breaking 0°C](https://www.economist.com/science-and-technology/2026/12/16/a-newly-discovered-material-superconducts-at-a-record-breaking-0c)<!-- HN:50939470:end -->
#### **Friday, December 18, 2026**
<!-- HN:50947831:start -->
* [50947831](https://news.social-protocols.org/stats?id=50947831) #5 22 points 4 comments -> [The Hacker News Field Sabotage Manual](https://ajaychavda.com/blog/hacker-news-field-sabotage-manual)<!-- HN:50947831:end --><!-- HN:50949528:start -->
* [50949528](https://news.social-protocols.org/stats?id=50949528) #6 9 points 3 comments -> [Show HN: Interactive map of who's funding whom in AI boom. Rabbit hole goes deep](https://valuationvertigo.com/map)<!-- HN:50949528:end --><!-- HN:50951007:start -->
* [50951007](https://news.social-protocols.org/stats?id=50951007) #18 7 points 5 comments -> [Show HN: I built a calendar where to-do list is part of the event](https://apps.apple.com/ph/app/daily-planner-zesfy/id6479947874)<!-- HN:50951007:end --><!-- HN:50957468:start -->
* [50957468](https://news.social-protocols.org/stats?id=50957468) #17 34 points 3 comments -> [Muse Glimmer 1.5](https://research.meta.ai/blog/muse-glimmer-1-5)<!-- HN:50957468:end -->
#### **Saturday, December 19, 2026**
<!-- HN:50909299:start -->
* [50909299](https://news.social-protocols.org/stats?id=50909299) #18 7 points 1 comments -> [Make More Grayspaces](https://www.lesswrong.com/posts/kJCZFvn5gY5C8nEwJ/make-more-grayspaces)<!-- HN:50909299:end --><!-- HN:50964278:start -->
* [50964278](https://news.social-protocols.org/stats?id=50964278) #17 20 points 3 comments -> [No Thanks](https://github.com/anthropics/rattle/pull/27)<!-- HN:50964278:end --><!-- HN:50965473:start -->
* [50965473](https://news.social-protocols.org/stats?id=50965473) #16 10 points 0 comments -> [FUTO](https://futo.tech)<!-- HN:50965473:end --><!-- HN:50968297:start -->
* [50968297](https://news.social-protocols.org/stats?id=50968297) #7 23 points 5 comments -> [No Thanks](https://github.com/anthropics/rattle/pull/27)<!-- HN:50968297:end --><!-- HN:50971192:start -->
* [50971192](https://news.social-protocols.org/stats?id=50971192) #9 89 points 16 comments -> [Fuck Dario Amodei](https://fuckdarioamodei.com)<!-- HN:50971192:end -->
#### **Sunday, December 20, 2026**
<!-- HN:50972351:start -->
* [50972351](https://news.social-protocols.org/stats?id=50972351) #21 81 points 1 comments -> [OpenAI's proof of the rank conjecture of Birch and Swinnerton-Dyer for EC over ℚ](https://github.com/openai/math/tree/82134501e62799757b9ca899d24403885c3dd1bf/preprints/The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026)<!-- HN:50972351:end --><!-- HN:50908800:start -->
* [50908800](https://news.social-protocols.org/stats?id=50908800) #21 73 points 15 comments -> [The Core Math Behind Transformers Was Invented in Soviet Georgia](https://valeman.medium.com/the-core-math-behind-transformers-was-not-invented-at-google-it-was-published-53-years-earlier-in-a07b44f37e01)<!-- HN:50908800:end --><!-- HN:50908720:start -->
* [50908720](https://news.social-protocols.org/stats?id=50908720) #30 93 points 22 comments -> [The Law of Leaky Abstractions (2002)](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/)<!-- HN:50908720:end --><!-- HN:50939041:start -->
* [50939041](https://news.social-protocols.org/stats?id=50939041) #23 3 points 0 comments -> [A Cheating Scandal at the World Stone Skimming Championship](https://www.espn.com/olympics/story/_/id/50782502/world-stone-skimming-championship-cheating-scandal)<!-- HN:50939041:end --><!-- HN:50973739:start -->
* [50973739](https://news.social-protocols.org/stats?id=50973739) #14 7 points 2 comments -> [What If Friday Night Was Anthropic's Move 37?](https://www.mdshare.online/s/9yhwjV1M1Ie1WGbYl_ZIy)<!-- HN:50973739:end --><!-- HN:50972876:start -->
* [50972876](https://news.social-protocols.org/stats?id=50972876) #10 455 points 210 comments -> [Cheapest/Fastest Uncensored DeepSeek v4.1 1214 Flash – 812 token/s](https://compute.cheap/models/deepseek-v4-1-flash)<!-- HN:50972876:end --><!-- HN:50977090:start -->
* [50977090](https://news.social-protocols.org/stats?id=50977090) #19 6 points 0 comments -> [Datasette-Enrichments-Re2 0.2a0](https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/)<!-- HN:50977090:end --><!-- HN:50977413:start -->
* [50977413](https://news.social-protocols.org/stats?id=50977413) #11 4 points 3 comments -> [You Can Tell](https://asciipr0n.com/bonnie/art.html)<!-- HN:50977413:end --><!-- HN:50979008:start -->
* [50979008](https://news.social-protocols.org/stats?id=50979008) #21 13 points 3 comments -> [Moral Deskilling: How AI Weakens the People Who Decide](https://smarterarticles.co.uk/moral-deskilling-how-ai-quietly-weakens-the-people-who-decide)<!-- HN:50979008:end --><!-- HN:50979814:start -->
* [50979814](https://news.social-protocols.org/stats?id=50979814) #25 8 points 1 comments -> [No Thanks](https://github.com/anthropics/rattle/pull/27)<!-- HN:50979814:end --><!-- HN:50981108:start -->
* [50981108](https://news.social-protocols.org/stats?id=50981108) #24 9 points 1 comments -> [My Thoughts on the Rust Rewrite of Postgres](https://philippemnoel.posthaven.com/my-thoughts-on-the-rust-rewrite-of-postgres)<!-- HN:50981108:end --><!-- HN:50982662:start -->
* [50982662](https://news.social-protocols.org/stats?id=50982662) #10 11 points 4 comments -> [Anthropic's Rattle Language Architecture Systematically Bricks ML Work](https://macintog.github.io/rattle-ml-audit/)<!-- HN:50982662:end -->