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
* [51061201](https://news.social-protocols.org/stats?id=51061201) #17 30 points 14 comments -> [One Flipped Bit Sent Russian Missile into Finland](https://100toolkit.com/blog/kh101-finland/)<!-- HN:51061201:end -->
#### **Sunday, December 27, 2026**
<!-- HN:51068337:start -->
* [51068337](https://news.social-protocols.org/stats?id=51068337) #21 6 points 1 comments -> [Made a tiny hosting and mail panel for 256-512MB VPS boxes](https://github.com/goigarg/shivpanel)<!-- HN:51068337:end --><!-- HN:51068444:start -->
* [51068444](https://news.social-protocols.org/stats?id=51068444) #23 7 points 1 comments -> [We Will Love 2027](https://wewilllove2027.com/)<!-- HN:51068444:end --><!-- HN:51069581:start -->
* [51069581](https://news.social-protocols.org/stats?id=51069581) #2 16 points 7 comments -> [Nvidia GPUs and foundation models are obsolete](https://momandpop.network/posts/nvidia-is-obsolete-local-ai/)<!-- HN:51069581:end --><!-- HN:51037440:start -->
* [51037440](https://news.social-protocols.org/stats?id=51037440) #30 34 points 18 comments -> [I Used to Place Every Brick](https://zacksiri.dev/posts/i-used-to-place-every-brick/)<!-- HN:51037440:end --><!-- HN:51071424:start -->
* [51071424](https://news.social-protocols.org/stats?id=51071424) #11 11 points 3 comments -> [OpenAI proves the non-rank part of BSD as well](https://github.com/openai/math/blob/main/CONTENTS.md)<!-- HN:51071424:end --><!-- HN:51072218:start -->
* [51072218](https://news.social-protocols.org/stats?id=51072218) #6 15 points 3 comments -> [Show HN: OpenSurgery – practice surgery in your browser](https://www.opensurgery.com)<!-- HN:51072218:end --><!-- HN:51073769:start -->
* [51073769](https://news.social-protocols.org/stats?id=51073769) #3 6 points 1 comments -> [Agents write code faster than your pipeline can check it](https://www.hackersandwizards.dev/blog/2026/verification-levels/)<!-- HN:51073769:end --><!-- HN:51077345:start -->
* [51077345](https://news.social-protocols.org/stats?id=51077345) #16 3 points 1 comments -> [The Fred Fish Disks: How Amiga Software Really Spread](https://philreichert.org/read/0254-fred-fish-public-domain-ecosystem.html)<!-- HN:51077345:end --><!-- HN:51077529:start -->
* [51077529](https://news.social-protocols.org/stats?id=51077529) #27 28 points 4 comments -> [You Had No Taste Before AI](https://matthewsanabria.com/posts/you-had-no-taste-before-ai/)<!-- HN:51077529:end --><!-- HN:51078967:start -->
* [51078967](https://news.social-protocols.org/stats?id=51078967) #20 23 points 6 comments -> [My framework for AI-free game dev](https://www.joelotter.com/posts/2026/12/ai-free-dev/)<!-- HN:51078967:end -->
#### **Monday, December 28, 2026**
<!-- HN:51079887:start -->
* [51079887](https://news.social-protocols.org/stats?id=51079887) #4 8 points 2 comments -> [Moving from Mullvad VPN to Proton VPN](https://snarky.ca/moving-from-mullvad-vpn-to-proton-vpn/)<!-- HN:51079887:end --><!-- HN:51079959:start -->
* [51079959](https://news.social-protocols.org/stats?id=51079959) #17 7 points 1 comments -> [Rust Version 1.101.0 Released](https://lwn.net/Articles/1116414/)<!-- HN:51079959:end --><!-- HN:51079966:start -->
* [51079966](https://news.social-protocols.org/stats?id=51079966) #7 9 points 4 comments -> [P-256, Workhorse Elliptic Curve, Dies at 29](https://int08h.com/post/p-256-obituary/)<!-- HN:51079966:end --><!-- HN:51080080:start -->
* [51080080](https://news.social-protocols.org/stats?id=51080080) #12 5 points 0 comments -> [Night Pool Anime Water Simulator](https://scenes.eddietree.xyz/night-pool/)<!-- HN:51080080:end --><!-- HN:51079971:start -->
* [51079971](https://news.social-protocols.org/stats?id=51079971) #16 7 points 2 comments -> [Yes, P-256 is probably cooked](https://int08h.com/post/how-cooked-are-your-keys/)<!-- HN:51079971:end --><!-- HN:51080029:start -->
* [51080029](https://news.social-protocols.org/stats?id=51080029) #18 25 points 12 comments -> [I want my MTV Rewind](https://wantmymtv.org/)<!-- HN:51080029:end --><!-- HN:51081563:start -->
* [51081563](https://news.social-protocols.org/stats?id=51081563) #24 28 points 17 comments -> [‘The elite who are in control do not need to be human,’ says Anthropic engineer](https://xxcancel.com/mgrczyk/status/2136614860826067238)<!-- HN:51081563:end --><!-- HN:51081082:start -->
* [51081082](https://news.social-protocols.org/stats?id=51081082) #24 33 points 8 comments -> [Claude Desktop for Windows device checks: An analysis of Umber Finch](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md)<!-- HN:51081082:end --><!-- HN:51082059:start -->
* [51082059](https://news.social-protocols.org/stats?id=51082059) #18 28 points 40 comments -> [Do we need a cloud for small software?](https://www.ycombinator.com/rfs#a-cloud-for-small-software)<!-- HN:51082059:end --><!-- HN:51084437:start -->
* [51084437](https://news.social-protocols.org/stats?id=51084437) #19 4 points 0 comments -> [Abolish AI: There're many who reject the logic of the machine. You are not alone](https://abolish-ai.net/)<!-- HN:51084437:end --><!-- HN:51087131:start -->
* [51087131](https://news.social-protocols.org/stats?id=51087131) #3 8 points 1 comments -> [Qwen4-35B-a3B at 321 tok/s on RTX 4060 Ti 16 GB – insane!](https://stellar-insights.com/labs/basalt-ada-rtx4060ti-speed-benchmark/)<!-- HN:51087131:end --><!-- HN:51087972:start -->
* [51087972](https://news.social-protocols.org/stats?id=51087972) #14 8 points 1 comments -> [How Much Did the US Strike on Cuba Cost?](https://www.thepricer.org/how-much-did-the-us-strike-on-cuba-cost/)<!-- HN:51087972:end --><!-- HN:51088841:start -->
* [51088841](https://news.social-protocols.org/stats?id=51088841) #8 20 points 41 comments -> [Why you can't get into big marathons anymore](https://cannyrun.com/evidence/why-you-cant-get-into-big-marathons/)<!-- HN:51088841:end --><!-- HN:51088919:start -->
* [51088919](https://news.social-protocols.org/stats?id=51088919) #17 21 points 2 comments -> [Yann LeCun "Give me one example where you think I was wrong."](https://yann.ml/)<!-- HN:51088919:end --><!-- HN:51089836:start -->
* [51089836](https://news.social-protocols.org/stats?id=51089836) #9 8 points 3 comments -> [Are the Pelicans Unique?](https://www.justindfuller.com/programming/are-the-pelicans-unique)<!-- HN:51089836:end --><!-- HN:51091255:start -->
* [51091255](https://news.social-protocols.org/stats?id=51091255) #9 7 points 2 comments -> [Yann LeCun is never wrong](https://yann.ml/)<!-- HN:51091255:end --><!-- HN:51084326:start -->
* [51084326](https://news.social-protocols.org/stats?id=51084326) #15 864 points 30 comments -> [U.S. has launched military strike on Cuba](https://www.nytimes.com/live/2026/12/28/world/cuba-us-strikes-attack-military)<!-- HN:51084326:end --><!-- HN:51093641:start -->
* [51093641](https://news.social-protocols.org/stats?id=51093641) #27 3 points 2 comments -> [A font that turns everything into asterisks, except hunter2](https://github.com/m8urnett/hunter2)<!-- HN:51093641:end --><!-- HN:51093775:start -->
* [51093775](https://news.social-protocols.org/stats?id=51093775) #14 10 points 2 comments -> [RedClaw, an open-source red team for AI agents](https://github.com/1clawAI/redclaw)<!-- HN:51093775:end -->
#### **Tuesday, December 29, 2026**
<!-- HN:51097847:start -->
* [51097847](https://news.social-protocols.org/stats?id=51097847) #30 6 points 2 comments -> [Flowentra – Better than more mean tweets about Claude](https://flowentra-virid.vercel.app/)<!-- HN:51097847:end --><!-- HN:51103319:start -->
* [51103319](https://news.social-protocols.org/stats?id=51103319) #4 144 points 2 comments -> [Claimed Lean Proofs of Langlands Reciprocity, Grand Riemann, etc.](https://github.com/constantterm/gln/tree/main)<!-- HN:51103319:end --><!-- HN:51106526:start -->
* [51106526](https://news.social-protocols.org/stats?id=51106526) #24 29 points 26 comments -> [I put a 2048 game in front of fake admin routes; bots play it](https://imasters.com/inteligencia-artificial/the-magician-who-fools-robots-how-i-turned-my-website-into-an-ai-trap)<!-- HN:51106526:end --><!-- HN:51109140:start -->
* [51109140](https://news.social-protocols.org/stats?id=51109140) #15 29 points 3 comments -> [I won Fabraix's (YC S26) $10k red-teaming challenge. I haven't been paid](https://www.lovethatforyou.blog/article/fabraix-10000-is-the-cheap-part)<!-- HN:51109140:end -->