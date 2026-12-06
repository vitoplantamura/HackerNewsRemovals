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

#### **Monday, November 30, 2026**
<!-- HN:50693352:start -->
* [50693352](https://news.social-protocols.org/stats?id=50693352) #16 7 points 2 comments -> [The BBC and the Myth of Impartiality](https://insights.mediaintegrity.center/p/the-bbc-and-the-myth-of-impartiality)<!-- HN:50693352:end --><!-- HN:50692564:start -->
* [50692564](https://news.social-protocols.org/stats?id=50692564) #5 274 points 160 comments -> [MIT cryptography workshop had a panel on "Understanding the Anthropic results"](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3)<!-- HN:50692564:end --><!-- HN:50699285:start -->
* [50699285](https://news.social-protocols.org/stats?id=50699285) #17 24 points 8 comments -> [Show HN: gh-stats – one self-hostable SVG card for a GitHub profile README](https://gh-stats.com/)<!-- HN:50699285:end --><!-- HN:50700582:start -->
* [50700582](https://news.social-protocols.org/stats?id=50700582) #7 195 points 179 comments -> [Jensen Huang's Return Is a Disgrace to the Tech Industry](https://nelson.cloud/jensen-huangs-return-is-a-disgrace-to-the-tech-industry/)<!-- HN:50700582:end --><!-- HN:50701963:start -->
* [50701963](https://news.social-protocols.org/stats?id=50701963) #4 23 points 43 comments -> [Americans Don't Like Being Told What to Think](https://www.wakeuptopolitics.com/p/americans-dont-like-being-told-what)<!-- HN:50701963:end --><!-- HN:50699325:start -->
* [50699325](https://news.social-protocols.org/stats?id=50699325) #15 40 points 40 comments -> [Ready Soldier One: Video Game Incentives and Law of Armed Conflict Compliance](https://lieber.westpoint.edu/ready-soldier-one-video-game-incentives-law-armed-conflict-compliance/)<!-- HN:50699325:end --><!-- HN:50703719:start -->
* [50703719](https://news.social-protocols.org/stats?id=50703719) #2 145 points 1 comments -> [Now It Can Be Told](https://scottaaronson.blog/?p=10405)<!-- HN:50703719:end --><!-- HN:50704044:start -->
* [50704044](https://news.social-protocols.org/stats?id=50704044) #18 43 points 1 comments -> [Anthropic to announce it cracked quantum-resistant ML-KEM encryption](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)<!-- HN:50704044:end --><!-- HN:50704996:start -->
* [50704996](https://news.social-protocols.org/stats?id=50704996) #13 152 points 38 comments -> [Philip Emanuel Weidmann, developer of Heretic, found dead in Bhopal](https://www.thehawk.in/news/states-and-uts/madhya-pradesh/mp-german-it-engineer-found-dead-in-bhopal)<!-- HN:50704996:end -->
#### **Tuesday, December 1, 2026**
<!-- HN:50712711:start -->
* [50712711](https://news.social-protocols.org/stats?id=50712711) #5 13 points 1 comments -> [Get in losers, we're building AI](https://geohot.github.io//blog/jekyll/update/2026/12/01/get-in-losers-were-building-ai.html)<!-- HN:50712711:end --><!-- HN:50714755:start -->
* [50714755](https://news.social-protocols.org/stats?id=50714755) #19 12 points 2 comments -> [Israeli Extremists Attack 2 Palestinian Churches in West Bank](https://www.nytimes.com/2026/12/01/world/middleeast/west-bank-settlers-violence.html)<!-- HN:50714755:end --><!-- HN:50718464:start -->
* [50718464](https://news.social-protocols.org/stats?id=50718464) #13 271 points 65 comments -> [Michael Caine Has Died](https://www.nytimes.com/2026/12/01/movies/michael-caine-dead.html)<!-- HN:50718464:end --><!-- HN:50718410:start -->
* [50718410](https://news.social-protocols.org/stats?id=50718410) #8 165 points 36 comments -> [Amazon releases its first open-weight model, Ergo](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)<!-- HN:50718410:end --><!-- HN:50718454:start -->
* [50718454](https://news.social-protocols.org/stats?id=50718454) #13 76 points 12 comments -> [Amazon Ergo](https://huggingface.co/collections/Amazon-FMR/amazon-ergo)<!-- HN:50718454:end --><!-- HN:50714945:start -->
* [50714945](https://news.social-protocols.org/stats?id=50714945) #1 737 points 2 comments -> [Advent of Code 2026](https://adventofcode.com/2026)<!-- HN:50714945:end --><!-- HN:50722372:start -->
* [50722372](https://news.social-protocols.org/stats?id=50722372) #2 244 points 1 comments -> [Warren Buffett has Died](https://www.nbcnews.com/business/business-news/warren-buffett-legendary-investor-oracle-omaha-dies-96-rcna130676)<!-- HN:50722372:end -->
#### **Wednesday, December 2, 2026**
<!-- HN:50669613:start -->
* [50669613](https://news.social-protocols.org/stats?id=50669613) #30 10 points 2 comments -> [Microcontrôland: Fictional country in Europe, simulated by 7 ESP32-S3 computers](https://www.microcontroland.org/en/projet.html)<!-- HN:50669613:end --><!-- HN:50724820:start -->
* [50724820](https://news.social-protocols.org/stats?id=50724820) #11 92 points 69 comments -> [Cognitive Surrender – Addyosmani.com](https://addyosmani.com/blog/cognitive-surrender/)<!-- HN:50724820:end --><!-- HN:50727349:start -->
* [50727349](https://news.social-protocols.org/stats?id=50727349) #3 31 points 33 comments -> [I'm tired of being around smokers – Xetera](https://xetera.dev/article/tired-of-smokers)<!-- HN:50727349:end --><!-- HN:50731511:start -->
* [50731511](https://news.social-protocols.org/stats?id=50731511) #5 8 points 2 comments -> [Codeberg has changed its Terms of Use](https://codeberg.org/Codeberg/org/compare/17bdb39b0c1ecd0e423f3ba592650ce57fcdfbf5..71149c7fc95ccfeae36109b5cddca339e4aa1473?files=TermsOfUse.md#diff-d760d688bb9b929b62db808bfc76abe4493d095a)<!-- HN:50731511:end --><!-- HN:50733034:start -->
* [50733034](https://news.social-protocols.org/stats?id=50733034) #30 3 points 1 comments -> [Devin Gets a GPU](https://devin.ai/blog/devin-gets-a-gpu)<!-- HN:50733034:end -->
#### **Thursday, December 3, 2026**
<!-- HN:50740384:start -->
* [50740384](https://news.social-protocols.org/stats?id=50740384) #7 7 points 1 comments -> [Huawei 5G Wins Connectivity Solution of the Year at Africa Tech Festival](https://www.huawei.com/en/news/2026/11/atf-connectivity-solution-award)<!-- HN:50740384:end --><!-- HN:50751895:start -->
* [50751895](https://news.social-protocols.org/stats?id=50751895) #11 8 points 1 comments -> [Bare-metal C LLM engine for a 2006 PS3 (150.7 tok/s, 137x llama.cpp)](https://github.com/veniallc/cell-llm)<!-- HN:50751895:end --><!-- HN:50749455:start -->
* [50749455](https://news.social-protocols.org/stats?id=50749455) #25 56 points 5 comments -> [Rex is now publicly available](https://www.superlogical.com/rex)<!-- HN:50749455:end -->
#### **Friday, December 4, 2026**
<!-- HN:50754395:start -->
* [50754395](https://news.social-protocols.org/stats?id=50754395) #21 10 points 4 comments -> [Chicago Restaurant Staff Expel Nick Fuentes and Throw Raw Beef](https://demokratis.co.id/en/fuentes-expelled-chicago-restaurant)<!-- HN:50754395:end --><!-- HN:50755775:start -->
* [50755775](https://news.social-protocols.org/stats?id=50755775) #6 30 points 1 comments -> [Qwen4 35B A3B – Artificial Analysis](https://artificialanalysis.ai/models/qwen4-35b-a3b)<!-- HN:50755775:end --><!-- HN:50766590:start -->
* [50766590](https://news.social-protocols.org/stats?id=50766590) #28 3 points 0 comments -> [OpenAI solved a huge problem in computer science and didn't even notice](https://aitechnews.digital/story/openai-solved-a-huge-problem-in-computer-science-and-didn-t-even-notice-e79d819d6915/)<!-- HN:50766590:end -->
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