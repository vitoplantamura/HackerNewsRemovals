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

#### **Saturday, December 5, 2026**
<!-- HN:50769114:start -->
* [50769114](https://news.social-protocols.org/stats?id=50769114) #6 34 points 14 comments -> [Millennium Prize Problems Update](https://www.claymath.org/news/millennium-prize-problems-update/)<!-- HN:50769114:end --><!-- HN:50717056:start -->
* [50717056](https://news.social-protocols.org/stats?id=50717056) #20 5 points 0 comments -> [Why Pilots Reduce Speed Before Crossing into Oceanic Airspace](https://simpleflying.com/why-pilots-slow-oceanic-crossings/)<!-- HN:50717056:end --><!-- HN:50769076:start -->
* [50769076](https://news.social-protocols.org/stats?id=50769076) #3 97 points 1 comments -> [OpenAI math papers: exotic four-spheres, smooth Poincaré conjecture false](https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026)<!-- HN:50769076:end --><!-- HN:50729996:start -->
* [50729996](https://news.social-protocols.org/stats?id=50729996) #29 3 points 0 comments -> [Snowflake bill has a quiet line for every copy](https://medium.com/@yanivleven/your-snowflake-bill-has-a-quiet-line-for-every-copy-7d3799efaaf9)<!-- HN:50729996:end --><!-- HN:50774280:start -->
* [50774280](https://news.social-protocols.org/stats?id=50774280) #29 42 points 21 comments -> [Pond – A Linux Operating System](https://www.butterfly.so/pond)<!-- HN:50774280:end --><!-- HN:50775658:start -->
* [50775658](https://news.social-protocols.org/stats?id=50775658) #5 84 points 1 comments -> [Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography/)<!-- HN:50775658:end --><!-- HN:50777447:start -->
* [50777447](https://news.social-protocols.org/stats?id=50777447) #11 10 points 0 comments -> [Nvidia announces new Jensen Huang with upgraded memory](https://lzon.ca/posts/blog/000098-jensen-upgrade/)<!-- HN:50777447:end --><!-- HN:50777942:start -->
* [50777942](https://news.social-protocols.org/stats?id=50777942) #16 4 points 4 comments -> [My Wi‑Fi was slow 15 feet from the router. Here is what fixed it](https://vigneshx.com/blog/14-fixing-my-home-wifi-with-a-coding-agent/)<!-- HN:50777942:end --><!-- HN:50778088:start -->
* [50778088](https://news.social-protocols.org/stats?id=50778088) #13 8 points 0 comments -> [Want to test a nice Calendar for iOS en macOS? DailyCal](https://testflight.apple.com/join/ftKEMP6Q)<!-- HN:50778088:end --><!-- HN:50729397:start -->
* [50729397](https://news.social-protocols.org/stats?id=50729397) #20 6 points 0 comments -> [The Asch Confirmity Experiments](https://en.wikipedia.org/wiki/Asch_conformity_experiments)<!-- HN:50729397:end -->
#### **Sunday, December 6, 2026**
<!-- HN:50779290:start -->
* [50779290](https://news.social-protocols.org/stats?id=50779290) #25 7 points 0 comments -> [What one pharmacy owner taught me that 2,400 cold emails couldn't](https://markuprx.com/blog/markuprx-postmortem)<!-- HN:50779290:end --><!-- HN:50779551:start -->
* [50779551](https://news.social-protocols.org/stats?id=50779551) #13 10 points 0 comments -> [Why did DoorDash Win (2025)?](https://www.danhock.co/p/why-did-doordash-win)<!-- HN:50779551:end --><!-- HN:50756007:start -->
* [50756007](https://news.social-protocols.org/stats?id=50756007) #21 5 points 0 comments -> [I bought 100 e-ink shelf tags for a project that fell through.Now they're clocks](https://terenceang.com/blog/2026-08-18-hema-esl-clock)<!-- HN:50756007:end --><!-- HN:50780266:start -->
* [50780266](https://news.social-protocols.org/stats?id=50780266) #11 8 points 1 comments -> [Show HN: Bebox – back end in a box, inside a single process](https://bebox.run)<!-- HN:50780266:end --><!-- HN:50783594:start -->
* [50783594](https://news.social-protocols.org/stats?id=50783594) #8 10 points 0 comments -> [Pentagon Orders Software Factories Cut Off from Internet](https://unbiasedheadlines.com/article/department-of-war-orders-software-factories-isolated-from-internet-senior)<!-- HN:50783594:end --><!-- HN:50719589:start -->
* [50719589](https://news.social-protocols.org/stats?id=50719589) #29 11 points 2 comments -> [Dexterity assessment of hospital workers: prospective comparative study](https://www.bmj.com/content/387/bmj-2024-081814)<!-- HN:50719589:end --><!-- HN:50786147:start -->
* [50786147](https://news.social-protocols.org/stats?id=50786147) #25 4 points 0 comments -> [Cities are for people, not cars](https://blauhai.at/articles/cities-are-for-people-not-cars)<!-- HN:50786147:end -->
#### **Monday, December 7, 2026**
<!-- HN:50789171:start -->
* [50789171](https://news.social-protocols.org/stats?id=50789171) #19 11 points 14 comments -> [FyshOS v0.1 – The First Fyne Desktop Distribution Makes a Splash](http://fyne.io/blog/2026/12/06/fyshos-0.1/)<!-- HN:50789171:end --><!-- HN:50789720:start -->
* [50789720](https://news.social-protocols.org/stats?id=50789720) #12 5 points 0 comments -> [How is this not a war](https://ai-watch.live/event/hk-water-supplies-department-e-application-breach)<!-- HN:50789720:end --><!-- HN:50794338:start -->
* [50794338](https://news.social-protocols.org/stats?id=50794338) #30 164 points 128 comments -> [Tesla, SpaceX Call Off Merger Talks](https://www.wsj.com/livecoverage/stock-market-today-dow-sp-500-nasdaq-12-07-2026/card/tesla-spacex-call-off-merger-talks-ZLBQIjMhclrcAMynQJPV)<!-- HN:50794338:end --><!-- HN:50801596:start -->
* [50801596](https://news.social-protocols.org/stats?id=50801596) #27 6 points 0 comments -> [Boob.horse](https://boob.horse/)<!-- HN:50801596:end -->
#### **Tuesday, December 8, 2026**
<!-- HN:50804112:start -->
* [50804112](https://news.social-protocols.org/stats?id=50804112) #12 13 points 3 comments -> [Alpöge Claims Claude Helped Prove the Abc Conjecture: Claimed vs. Verified](https://explainx.ai/blog/levent-alpoge-abc-conjecture-vojta-claude-lean-statements-only-claimed-vs-verified-december-2026)<!-- HN:50804112:end --><!-- HN:50807159:start -->
* [50807159](https://news.social-protocols.org/stats?id=50807159) #27 14 points 6 comments -> [Germany's AfD becomes first far-right party to lead a state since WWII](https://www.dw.com/en/germanys-afd-becomes-first-far-right-party-to-lead-a-state-since-wwii/live-80147209)<!-- HN:50807159:end --><!-- HN:50807427:start -->
* [50807427](https://news.social-protocols.org/stats?id=50807427) #6 7 points 0 comments -> [Show HN: Ladybird browser engine ported to Android](https://tenlux.tech/ladybird/en/)<!-- HN:50807427:end --><!-- HN:50807101:start -->
* [50807101](https://news.social-protocols.org/stats?id=50807101) #15 8 points 1 comments -> [Deep Research Agents to Try in 2027](https://extranous.com/blog/top-deep-research-ai-tools-2027/)<!-- HN:50807101:end --><!-- HN:50774076:start -->
* [50774076](https://news.social-protocols.org/stats?id=50774076) #24 8 points 0 comments -> [Markdown Is Not a Firewall: four coding agents, one rules file, four boundaries](https://arxiv.org/abs/2611.27112)<!-- HN:50774076:end --><!-- HN:50807349:start -->
* [50807349](https://news.social-protocols.org/stats?id=50807349) #8 296 points 201 comments -> ['War Thunder' Forum, Famous for Leaking Government Secrets, Is Shutting Down](https://warthunder.com/en/news/10366-the-war-thunder-forum-closure-en)<!-- HN:50807349:end --><!-- HN:50765356:start -->
* [50765356](https://news.social-protocols.org/stats?id=50765356) #16 86 points 0 comments -> [Solving the 1B Concurrent Connections (C1B) Problem on My Laptop](https://kyle.cascade.family/posts/solving-the-1-billion-concurrent-connections-c1b-problem-on-my-laptop/)<!-- HN:50765356:end --><!-- HN:50815150:start -->
* [50815150](https://news.social-protocols.org/stats?id=50815150) #11 9 points 4 comments -> [You-Must-Not-Be-in-My-Tribe Disease](https://asopposedtowhat.com/posts/you-must-not-be-in-my-tribe-disease/)<!-- HN:50815150:end -->
#### **Wednesday, December 9, 2026**
<!-- HN:50818115:start -->
* [50818115](https://news.social-protocols.org/stats?id=50818115) #24 40 points 40 comments -> [Apple launches iPhone which can be restricted remotely for missed payments](https://9to5mac.com/2026/12/07/apple-launches-new-way-to-buy-iphone-with-managed-financing/)<!-- HN:50818115:end --><!-- HN:50758002:start -->
* [50758002](https://news.social-protocols.org/stats?id=50758002) #24 5 points 1 comments -> [Why put a certificate inside a certificate?](https://unmitigatedrisk.com/2026/12/why-put-a-certificate-inside-a-certificate/)<!-- HN:50758002:end --><!-- HN:50825340:start -->
* [50825340](https://news.social-protocols.org/stats?id=50825340) #15 10 points 0 comments -> [Years Long Infiltration of a Clearnet Pedophile Advocacy Network](https://gpatricksec.substack.com/p/hidden-in-plain-site-a-years-long)<!-- HN:50825340:end --><!-- HN:50829535:start -->
* [50829535](https://news.social-protocols.org/stats?id=50829535) #11 6 points 1 comments -> [Ergotamine-Coder-26B-A3B: 3.4B-active local coder for Apple Silicon (Apache 2.0)](https://github.com/RemergentSky/ergotamine)<!-- HN:50829535:end --><!-- HN:50830002:start -->
* [50830002](https://news.social-protocols.org/stats?id=50830002) #10 29 points 12 comments -> [In software, anime tits are a good sign](https://blog.vaxry.net/articles/2026-animeTits)<!-- HN:50830002:end -->
#### **Thursday, December 10, 2026**
<!-- HN:50832504:start -->
* [50832504](https://news.social-protocols.org/stats?id=50832504) #22 24 points 10 comments -> [Always the one reaching out? Good. Stay that way.](https://soonly.com/always-the-one-reaching-out/)<!-- HN:50832504:end --><!-- HN:50836008:start -->
* [50836008](https://news.social-protocols.org/stats?id=50836008) #21 12 points 7 comments -> [P=NP claim (lean verified) by Nielsen, Semita [pdf]](https://philpapers.org/archive/NIEPND.pdf)<!-- HN:50836008:end --><!-- HN:50841736:start -->
* [50841736](https://news.social-protocols.org/stats?id=50841736) #12 9 points 3 comments -> [Fly consolidating 17 datacenters into 6](https://fly.io/region-consolidation)<!-- HN:50841736:end --><!-- HN:50841671:start -->
* [50841671](https://news.social-protocols.org/stats?id=50841671) #16 84 points 42 comments -> [Like Sabine Hossenfelder, I Was Offered Money to Tell You AI Will Kill Us](https://www.youtube.com/watch?v=claxN4oxDuY)<!-- HN:50841671:end --><!-- HN:50845418:start -->
* [50845418](https://news.social-protocols.org/stats?id=50845418) #23 24 points 8 comments -> [Netanyahu is ousted as prime minister of Israel](https://www.cnn.com/world/video/netanyahu-is-ousted-as-prime-minister-israel-digvid-vrtc)<!-- HN:50845418:end -->
#### **Friday, December 11, 2026**
<!-- HN:50851871:start -->
* [50851871](https://news.social-protocols.org/stats?id=50851871) #7 9 points 0 comments -> [The Tragedy of Emmanuel Macron](https://worksinprogress.co/issue/the-tragedy-of-emmanuel-macron/)<!-- HN:50851871:end --><!-- HN:50788801:start -->
* [50788801](https://news.social-protocols.org/stats?id=50788801) #22 43 points 40 comments -> [My bike was stolen. I tracked it down and got it back](https://duggan.ie/posts/my-bike-was-stolen-i-tracked-it-down-and-got-it-back)<!-- HN:50788801:end --><!-- HN:50851912:start -->
* [50851912](https://news.social-protocols.org/stats?id=50851912) #7 369 points 146 comments -> [Whoops We All Relied on Microsoft and Got Burned Again](https://matduggan.com/whoops-we-all-relied-on-microsoft-and-got-burned-again/)<!-- HN:50851912:end --><!-- HN:50857213:start -->
* [50857213](https://news.social-protocols.org/stats?id=50857213) #17 5 points 2 comments -> [Reasons I Am Holding the Line on AI Programming](https://www.boringcactus.com/2026/11/30/not-ai-programming.html)<!-- HN:50857213:end --><!-- HN:50856029:start -->
* [50856029](https://news.social-protocols.org/stats?id=50856029) #12 350 points 219 comments -> [Revealed: UK Police Are Using Phone-Extraction Technology Against Activists](https://zeteo.uk/p/revealed-how-uk-police-use-phone)<!-- HN:50856029:end -->