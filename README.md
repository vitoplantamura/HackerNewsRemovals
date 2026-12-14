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
* [50851871](https://news.social-protocols.org/stats?id=50851871) #7 9 points 0 comments -> [The Tragedy of Emmanuel Macron](https://worksinprogress.co/issue/the-tragedy-of-emmanuel-macron/)<!-- HN:50851871:end --><!-- HN:50851912:start -->
* [50851912](https://news.social-protocols.org/stats?id=50851912) #7 369 points 146 comments -> [Whoops We All Relied on Microsoft and Got Burned Again](https://matduggan.com/whoops-we-all-relied-on-microsoft-and-got-burned-again/)<!-- HN:50851912:end --><!-- HN:50857213:start -->
* [50857213](https://news.social-protocols.org/stats?id=50857213) #17 5 points 2 comments -> [Reasons I Am Holding the Line on AI Programming](https://www.boringcactus.com/2026/11/30/not-ai-programming.html)<!-- HN:50857213:end -->
#### **Saturday, December 12, 2026**
<!-- HN:50861492:start -->
* [50861492](https://news.social-protocols.org/stats?id=50861492) #26 10 points 5 comments -> [Pesto – free, open-source desktop client for Kubernetes](https://pesto.pt/)<!-- HN:50861492:end --><!-- HN:50834397:start -->
* [50834397](https://news.social-protocols.org/stats?id=50834397) #13 6 points 5 comments -> [I almost got free McDonald's for life](https://tahag.dev/posts/mcdelivery-almost-free-order-bug)<!-- HN:50834397:end --><!-- HN:50868371:start -->
* [50868371](https://news.social-protocols.org/stats?id=50868371) #7 14 points 2 comments -> [I looked at 767 YC startups](https://chrystianschutz.com/blog/yc-767-startups/)<!-- HN:50868371:end --><!-- HN:50864383:start -->
* [50864383](https://news.social-protocols.org/stats?id=50864383) #13 36 points 1 comments -> [Acorn Computers co-founder Chris Curry has died](https://www.bbc.co.uk/news/articles/cw62p1pevy79o)<!-- HN:50864383:end --><!-- HN:50869132:start -->
* [50869132](https://news.social-protocols.org/stats?id=50869132) #17 40 points 17 comments -> [Is Your Son Giving His Computer an Allowance?](https://dennis.text-incubation.com/)<!-- HN:50869132:end -->
#### **Sunday, December 13, 2026**
<!-- HN:50871509:start -->
* [50871509](https://news.social-protocols.org/stats?id=50871509) #18 4 points 9 comments -> [Cat Petting Simulator – Astra 6.3 Edition](https://dthree.github.io/cat-petting-simluator-2-0/)<!-- HN:50871509:end --><!-- HN:50874821:start -->
* [50874821](https://news.social-protocols.org/stats?id=50874821) #17 4 points 1 comments -> [All-uncensored-AI: Your own uncensored AI on your computer or phone. One](https://github.com/51bodila/all-uncensored-ai)<!-- HN:50874821:end --><!-- HN:50874344:start -->
* [50874344](https://news.social-protocols.org/stats?id=50874344) #5 31 points 41 comments -> [Ace Music V1 Flash: Local open weight text to song](https://github.com/ACE-Music/ACE-Music-V1-Flash)<!-- HN:50874344:end --><!-- HN:50879112:start -->
* [50879112](https://news.social-protocols.org/stats?id=50879112) #26 19 points 4 comments -> [TikTok permanently banned Palestinian-American Hamzah Saadah with 7M followers](https://twitter.com/JimmyJ4thewin/status/2131855610748514452)<!-- HN:50879112:end --><!-- HN:50881264:start -->
* [50881264](https://news.social-protocols.org/stats?id=50881264) #10 10 points 2 comments -> [Proof of the Dao De Jing 42 Conjecture](https://github.com/yuj1r0/dao42)<!-- HN:50881264:end -->
#### **Monday, December 14, 2026**
<!-- HN:50884989:start -->
* [50884989](https://news.social-protocols.org/stats?id=50884989) #19 18 points 10 comments -> [MIT professors envision a new university to address engineer shortage](https://www.unionleader.com/news/nation-world/mit-professors-envision-a-new-university-to-address-engineer-shortage-f1597b57)<!-- HN:50884989:end --><!-- HN:50886001:start -->
* [50886001](https://news.social-protocols.org/stats?id=50886001) #7 70 points 11 comments -> [Instagram, WhatsApp, Muse, and other Meta products down](https://www.reuters.com/technology/metas-instagram-facebook-whatsapp-down-thousands-us-users-downdetector-shows-2026-12-14/)<!-- HN:50886001:end --><!-- HN:50887789:start -->
* [50887789](https://news.social-protocols.org/stats?id=50887789) #9 4 points 0 comments -> [God Gives Sleep to His Beloved](https://jeremysarber.com/god-gives-sleep-to-his-beloved)<!-- HN:50887789:end --><!-- HN:50888817:start -->
* [50888817](https://news.social-protocols.org/stats?id=50888817) #10 5 points 0 comments -> [AI Doomer arguments are surprisingly unpersuasive](https://blog.caseyhandmer.com/2026/12/13/ai-doomer-arguments-are-surprisingly-unpersuasive-given-that-persuasion-is-a-skill-that-can-be-learned/)<!-- HN:50888817:end --><!-- HN:50888819:start -->
* [50888819](https://news.social-protocols.org/stats?id=50888819) #13 22 points 41 comments -> [AI Is Not Intelligent](https://firstthings.com/ai-is-not-intelligent/)<!-- HN:50888819:end --><!-- HN:50890645:start -->
* [50890645](https://news.social-protocols.org/stats?id=50890645) #11 5 points 0 comments -> [Show HN: I built a multiplayer RTS game using GPT-Astra 6.3](https://www.rtsonline.io/)<!-- HN:50890645:end --><!-- HN:50890670:start -->
* [50890670](https://news.social-protocols.org/stats?id=50890670) #22 6 points 2 comments -> [Docker Stud?](https://dockerstud.io/)<!-- HN:50890670:end --><!-- HN:50891618:start -->
* [50891618](https://news.social-protocols.org/stats?id=50891618) #12 7 points 1 comments -> [Politeness Is a Security Risk: Every Reply Feeds the Profiling Machine](https://smarterarticles.co.uk/politeness-is-a-security-risk-why-every-reply-feeds-the-profiling-machine)<!-- HN:50891618:end --><!-- HN:50889685:start -->
* [50889685](https://news.social-protocols.org/stats?id=50889685) #19 30 points 40 comments -> [AI Wealth Is Transforming Philanthropy](https://www.newyorker.com/news/annals-of-money/ai-wealth-is-already-transforming-philanthropy)<!-- HN:50889685:end --><!-- HN:50891117:start -->
* [50891117](https://news.social-protocols.org/stats?id=50891117) #25 9 points 0 comments -> [Show HN: DevBeacon – See which AI coding agents need you, from the Mac notch](https://www.mjanssen.nl/devbeacon/)<!-- HN:50891117:end --><!-- HN:50891585:start -->
* [50891585](https://news.social-protocols.org/stats?id=50891585) #10 -> [Fable 5 distilled into Qwen4 called a "coding beast"](https://www.davidborish.com/post/fable-5-distilled-into-open-weight-qwen4-lands-on-hugging-face)<!-- HN:50891585:end --><!-- HN:50890802:start -->
* [50890802](https://news.social-protocols.org/stats?id=50890802) #23 11 points 1 comments -> [Show HN: P3dK – a 3D-printing workbench that runs in the browser](https://p3dk.com/)<!-- HN:50890802:end --><!-- HN:50896787:start -->
* [50896787](https://news.social-protocols.org/stats?id=50896787) #27 25 points 14 comments -> [Show HN: SVG that boots Linux](https://svglinux.pages.dev)<!-- HN:50896787:end --><!-- HN:50830528:start -->
* [50830528](https://news.social-protocols.org/stats?id=50830528) #25 61 points 54 comments -> [The Strange 18-Century Moral Panic over Reading Novels](https://www.openculture.com/2026/12/when-a-reading-plague-swept-across-18th-century-europe.html)<!-- HN:50830528:end --><!-- HN:50825167:start -->
* [50825167](https://news.social-protocols.org/stats?id=50825167) #28 23 points 0 comments -> [One Postgres branch after another](https://boringsql.com/posts/how-postgresql-branching/)<!-- HN:50825167:end -->