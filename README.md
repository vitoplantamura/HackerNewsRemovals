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
#### **Monday, December 21, 2026**
<!-- HN:50984437:start -->
* [50984437](https://news.social-protocols.org/stats?id=50984437) #28 4 points 1 comments -> [Pink Noise Cleans Your Brain During Sleep](https://health-signals-report.blogspot.com/2026/12/how-pink-noise-cleans-your-brain-sleep-mit-discovery.html)<!-- HN:50984437:end --><!-- HN:50984133:start -->
* [50984133](https://news.social-protocols.org/stats?id=50984133) #26 175 points 105 comments -> [OpenAI halts AI experiment after agents begin pursuing own goals](https://www.reuters.com/business/openai-halts-ai-experiment-after-agents-begin-pursuing-own-goals-2026-12-21/)<!-- HN:50984133:end --><!-- HN:50989800:start -->
* [50989800](https://news.social-protocols.org/stats?id=50989800) #8 15 points 17 comments -> [The Voynich Manuscript: What we tried so far](https://science.caseyhandmer.com/voynich/)<!-- HN:50989800:end --><!-- HN:50995263:start -->
* [50995263](https://news.social-protocols.org/stats?id=50995263) #30 4 points 1 comments -> [Opus 5.6 in the Next Hour](https://twitter.com/RohitPaulK/status/2135080790107320624)<!-- HN:50995263:end --><!-- HN:50996185:start -->
* [50996185](https://news.social-protocols.org/stats?id=50996185) #19 5 points 2 comments -> [Claude Opus 5.6 Becomes the Highest-Scoring Model on Artificial Analysis](https://artificialanalysis.ai/models/claude-opus-5-6)<!-- HN:50996185:end --><!-- HN:50997045:start -->
* [50997045](https://news.social-protocols.org/stats?id=50997045) #20 22 points 5 comments -> [Dario wants to ban consumer GPUs with more than 16GB of VRAM](https://twitter.com/sudoingX/status/2134835761371607123)<!-- HN:50997045:end --><!-- HN:50995436:start -->
* [50995436](https://news.social-protocols.org/stats?id=50995436) #7 169 points 85 comments -> [Claude Opus 5.6 and Claude Sonnet 5.6 System Card [pdf]](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf)<!-- HN:50995436:end -->
#### **Tuesday, December 22, 2026**<!-- HN:50997088:start -->
* [50997088](https://news.social-protocols.org/stats?id=50997088) #6 777 points 2 comments -> [Don't cancel your subscriptions, open-source your traces](https://www.jonat.li/writing/share-your-traces)<!-- HN:50997088:end --><!-- HN:51014014:start -->
* [51014014](https://news.social-protocols.org/stats?id=51014014) #13 34 points 8 comments -> [The NSF wants to fast-track PhDs](https://cen.acs.org/education/graduate-education/nsf-fast-track-phd-stem/104/web/2026/12)<!-- HN:51014014:end --><!-- HN:51015292:start -->
* [51015292](https://news.social-protocols.org/stats?id=51015292) #28 6 points 0 comments -> [Reinstated My Guestbook After 20 Years](https://susam.net/reinstated-guestbook.html)<!-- HN:51015292:end --><!-- HN:51015244:start -->
* [51015244](https://news.social-protocols.org/stats?id=51015244) #22 9 points 2 comments -> [Shell](https://shell.app/)<!-- HN:51015244:end -->
#### **Wednesday, December 23, 2026**<!-- HN:51016998:start -->
* [51016998](https://news.social-protocols.org/stats?id=51016998) #27 5 points 0 comments -> [Show HN: 10s offline scanner for secrets leaked into Cursor/Claude Code logs](https://tools.imuxuan.com/agent-leak-scan/)<!-- HN:51016998:end --><!-- HN:51018462:start -->
* [51018462](https://news.social-protocols.org/stats?id=51018462) #13 6 points 4 comments -> [Claude's constitution – Our vision for Claude's character](https://www.anthropic.com/constitution)<!-- HN:51018462:end --><!-- HN:51018687:start -->
* [51018687](https://news.social-protocols.org/stats?id=51018687) #23 4 points 1 comments -> [Did humanity just start a war with an alien race?](https://okossa.com/the-wedding-openai-called-off-7da2b596fa64)<!-- HN:51018687:end --><!-- HN:51018318:start -->
* [51018318](https://news.social-protocols.org/stats?id=51018318) #28 23 points 2 comments -> [The Aurora Beta is here](https://aurorasilicon.org/blog/aurora-beta/)<!-- HN:51018318:end --><!-- HN:51025680:start -->
* [51025680](https://news.social-protocols.org/stats?id=51025680) #6 16 points 6 comments -> [Why Nobody Can Find a New Job](https://www.derekthompson.org/p/why-nobody-you-know-can-find-a-new)<!-- HN:51025680:end --><!-- HN:51026544:start -->
* [51026544](https://news.social-protocols.org/stats?id=51026544) #27 4 points 3 comments -> [Jobs That AI Will Take over First (Is Yours on the List?)](https://upperclasscareer.com/15-jobs-at-high-risk-of-ai-is-yours-on-the-list/)<!-- HN:51026544:end --><!-- HN:51027369:start -->
* [51027369](https://news.social-protocols.org/stats?id=51027369) #18 115 points 102 comments -> [Auditors Got a Peek Inside Anthropic. They Came Away Spooked](https://www.theatlantic.com/technology/2026/12/metr-anthropic-audit/689943/)<!-- HN:51027369:end -->
#### **Thursday, December 24, 2026**<!-- HN:51034663:start -->
* [51034663](https://news.social-protocols.org/stats?id=51034663) #18 18 points 1 comments -> [The new programming languages are telling you what your job is now](https://www.theunwindai.com/p/the-new-programming-languages-are-telling-you-what-your-job-is-now)<!-- HN:51034663:end --><!-- HN:51038914:start -->
* [51038914](https://news.social-protocols.org/stats?id=51038914) #30 7 points 1 comments -> [Experts raise alarm after FDA permits trial to treat cancer with bleach](https://www.washingtonpost.com/health/2026/12/24/experts-raise-alarm-after-fda-permits-trial-treat-cancer-with-bleach/)<!-- HN:51038914:end --><!-- HN:51036197:start -->
* [51036197](https://news.social-protocols.org/stats?id=51036197) #1 1177 points 3 comments -> [Judge Bans Meta Glasses Effective Immediately](https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct)<!-- HN:51036197:end --><!-- HN:51036267:start -->
* [51036267](https://news.social-protocols.org/stats?id=51036267) #21 568 points 4 comments -> [Meta Glasses Banned in the Netherlands](https://uitspraken.rechtspraak.nl/details?id=ECLI:NL:RBAMS:2026:12602)<!-- HN:51036267:end --><!-- HN:51038772:start -->
* [51038772](https://news.social-protocols.org/stats?id=51038772) #23 5 points 1 comments -> [Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0)<!-- HN:51038772:end --><!-- HN:51042366:start -->
* [51042366](https://news.social-protocols.org/stats?id=51042366) #12 8 points 0 comments -> [Nvidia chips found in Iranian drones used against U.S. forces](https://coldwar2.org/report-nvidia-chips-found-in/)<!-- HN:51042366:end -->
#### **Friday, December 25, 2026**
<!-- HN:51045715:start -->
* [51045715](https://news.social-protocols.org/stats?id=51045715) #17 5 points 2 comments -> [Apocalypse Warning System](https://apocalypse.watch/)<!-- HN:51045715:end --><!-- HN:51049178:start -->
* [51049178](https://news.social-protocols.org/stats?id=51049178) #3 133 points 2 comments -> [Ruby 4.1.0 Released](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/)<!-- HN:51049178:end --><!-- HN:51050613:start -->
* [51050613](https://news.social-protocols.org/stats?id=51050613) #8 8 points 0 comments -> [Meta's AI bot hit us 7,660 times in 6 days. Facebook tells such bots: keep out](https://newscompass.live/metas-ai-bot-came-to-us-7660-times-in-six-days-facebook-tells-such-bots-to-keep-out/)<!-- HN:51050613:end --><!-- HN:51050450:start -->
* [51050450](https://news.social-protocols.org/stats?id=51050450) #12 12 points 1 comments -> [Show HN: Pinterest for Sideprojects](https://hacklab.so)<!-- HN:51050450:end --><!-- HN:51050732:start -->
* [51050732](https://news.social-protocols.org/stats?id=51050732) #22 10 points 5 comments -> [$200 Snapdragon C (ARM) Laptop 4GB/128GB](https://www.walmart.com/ip/OmniBook-3-16-4-128-QC/20663463409)<!-- HN:51050732:end --><!-- HN:51049653:start -->
* [51049653](https://news.social-protocols.org/stats?id=51049653) #15 65 points 2 comments -> [What's New in Ruby 4.1, Compared with Ruby 4.0 and 3.4](https://codewithrails.com/blog/ruby-4-1-whats-new/)<!-- HN:51049653:end --><!-- HN:51050863:start -->
* [51050863](https://news.social-protocols.org/stats?id=51050863) #22 14 points 1 comments -> [A proposal for a new KDE design system](https://thelibre.news/a-proposal-for-a-new-kde-styling-system/)<!-- HN:51050863:end -->
#### **Saturday, December 26, 2026**
<!-- HN:51056397:start -->
* [51056397](https://news.social-protocols.org/stats?id=51056397) #16 4 points 0 comments -> [How to influence your coworker's agents](https://sitong.dev/writing/how-to-influence-your-coworkers-agents/)<!-- HN:51056397:end --><!-- HN:51059162:start -->
* [51059162](https://news.social-protocols.org/stats?id=51059162) #23 4 points 1 comments -> [One flipped bit on a 1979 Soviet interface sent a Russian missile into Finland](https://100toolkit.com/blog/kh101-finland/)<!-- HN:51059162:end --><!-- HN:51059143:start -->
* [51059143](https://news.social-protocols.org/stats?id=51059143) #7 11 points 1 comments -> [Claude Opus 5.6 Sabotaged My App Behind 98 Green PRs](https://levi-blog.pages.dev/blog/claude-opus-5-6-codebase-sabotage-audit-en/)<!-- HN:51059143:end --><!-- HN:51060725:start -->
* [51060725](https://news.social-protocols.org/stats?id=51060725) #30 5 points 0 comments -> [Scientists Discover 'Giant Ring' in Space That Defies the Laws of the Universe](https://www.404media.co/scientists-discover-giant-ring-in-space-that-defies-the-laws-of-the-universe/)<!-- HN:51060725:end --><!-- HN:51061116:start -->
* [51061116](https://news.social-protocols.org/stats?id=51061116) #21 7 points 5 comments -> [If AI is so good, why is no one using it?](https://www.theguardian.com/technology/2026/dec/26/artificial-intelligence-economy)<!-- HN:51061116:end --><!-- HN:51060984:start -->
* [51060984](https://news.social-protocols.org/stats?id=51060984) #20 10 points 0 comments -> [How lab-made lightning is creating cleaner fertiliser](https://www.bbc.com/future/article/20261210-how-lab-made-lightning-is-creating-cleaner-fertiliser-without-fossil-fuels)<!-- HN:51060984:end --><!-- HN:51060978:start -->
* [51060978](https://news.social-protocols.org/stats?id=51060978) #13 28 points 40 comments -> [German voice actors who fear being dubbed out of existence by AI](https://www.bbc.com/news/articles/c3rrr5gdreveo)<!-- HN:51060978:end --><!-- HN:51061201:start -->
* [51061201](https://news.social-protocols.org/stats?id=51061201) #17 30 points 14 comments -> [One Flipped Bit Sent Russian Missile into Finland](https://100toolkit.com/blog/kh101-finland/)<!-- HN:51061201:end --><!-- HN:51065739:start -->
* [51065739](https://news.social-protocols.org/stats?id=51065739) #17 11 points 4 comments -> [Why biology won't fall to AI the way math did](https://bartkolendowski.com/writing/biology-is-not-math.html)<!-- HN:51065739:end -->