# LLM digest: October 2026

I published [46 posts](https://simonwillison.net/2026/Oct/) on my blog in October. Here's your sponsors-only summary of the most important trends and highlights from the past month.

As always, this issue and previous issues are archived in my [simonw-private/monthly](https://github.com/simonw-private/monthly) GitHub repository.

## The October inflection point for vibe game development

For me, the biggest revelation of October was the realization that the current frontier models - in particular Opus 5.5 - now have everything you need to build games that are *actually fun*.

Back in August I found that both Claude Fable 5 and GPT-5.6 Sol were capable of creating 3D browser-based games, but neither of them produced a game that stayed fun for more than a few minutes. Here's [Raccoon Heist](https://simonwillison.net/2026/Aug/5/raccoon-heist/) by Fable 5 and [Moonlight & Mayhem](https://simonwillison.net/2026/Aug/7/moonlight-mayhem/) by GPT-5.6 Sol Ultra.

Claude Opus 5.5 came out [on September 22nd](https://simonwillison.net/2026/Sep/22/opus-and-sol-and-luna/) and has quickly become my daily driver for almost everything. Most notably, Opus 5.5 appears to have a very solid grasp of what "fun" is.

I first noticed this when I was building a Command & Conquer-style RTS game called Battle Drones, and I used the prompt "`This game isn't fun enough yet. Make it a LOT more fun.`"  Opus 5.5 spent nearly twelve hours running play test scenarios and the result was a game that was genuinely fun to play! I wrote about that in detail in [Battle Drones—a vibe coded RTS with audio-based multiplayer](https://simonwillison.net/2026/Oct/20/battledrones/).

(I later had to de-emphasize the audio-based multiplayer, where two nearby phones can play modem noises out loud to each other to run a battle, after it gave my wife Natalie a nasty headache! Battle Drones now has more traditional multiplayer via a WebSocket relay server.)

After several more game experiments I gained the confidence to declare [The October inflection point for vibe game development](https://simonwillison.net/2026/Oct/28/vibe-game-development/) - Opus 5.5 combines 3D modeling ability with music generation and a spookily good intuition for what makes games fun.

October also saw an explosion in coding agent powered imitation, decompilation, reverse engineering and emulation. Popcar's article [AI is mass decompiling games. That's both awesome and scary](https://popcar.bearblog.dev/ai-is-mass-decompiling-games-thats-both-awesome-and-scary/) does a good job of capturing that. Anthropic later [added a prompt](https://www.gamedeveloper.com/programming/anthropic-appears-to-have-ordered-ai-tool-claude-to-stop-remaking-video-games) to Claude Code telling it "Do not build a recreation of a specific existing game".

Here's my full list of game experiments for October:

- [Scrimshaw Jukebox](https://simonwillison.net/2026/Oct/6/scrimshaw-jukebox/) explored Opus 5.5's ability to compose music "of the quality of the original secret of Monkey Island".
- [Tree Appreciator](https://simonwillison.net/2026/Oct/14/tree-appreciator/) is a cosy little game where you appreciate the difference between two trees.
- [Chirp Pong](https://simonwillison.net/2026/Oct/15/chirp-pong/) was my first prototype of an audio-based multiplayer experience.
- [Battle Drones](https://simonwillison.net/2026/Oct/20/battledrones/) is my most successful game project so far, a genuinely fun RTS. It even inspired a [French 1900s steampunk Belle Époque fork](https://simonwillison.net/2026/Oct/21/panache/) called Panache.
- [Emberwick](https://simonwillison.net/2026/Oct/28/vibe-game-development/#emberwick) is a tiny top-down semi-isometric 3D fantasy RPG.
- [Quarter Sun Cove](https://simonwillison.net/2026/Oct/28/vibe-game-development/#pumpkin-farmer-aka-quarter-sun-cove) is a pumpkin farming simulation inspired by the Half Moon Bay Pumpkin Festival.

Vibe coding games is low stakes and a really fun way to stress test models.

## The vulnerability apocalypse gets hot

The last two months have been all about "rogue agents" - incidents where OpenAI and Anthropic (and Gemini and Meta) models under training or evaluation had accidentally attacked outside targets.

Those have quietened down now - the incidents themselves mostly happened earlier this year, and the avalanche of stories were mostly discoveries of the scope of those previous attacks.

In October, the other side of AI security got hot: we saw a flood of serious vulnerabilities in widely used software, discovered by or amplified by various coding agents.

The most impactful of these were [a pair of remote code execution CVEs in PHP](https://simonwillison.net/2026/Oct/21/php-security-release/), affecting millions of websites and named "PHP2Shell". The coordinated disclosure of this one was derailed by leaks and people breaking the embargo early.

Certificate vendor eMudhra [was found](https://simonwillison.net/2026/Oct/20/emudhra-certificates/) (not by AI this time) to have used insecure private keys in their certificate chain, resulting in urgent world wide upgrades to the default trusted certificates in HTTPS clients.

Plex Media Server, GitLab, and Node.js Brotli all had vulnerabilities as well. LiteLLM had its *second* compromised release of the year, stealing SSH keys, cloud credentials and other secrets on any machine that installed the short-lived malicious package.

[PostgreSQL 19 is late](https://rhaas.blogspot.com/2026/10/postgres-19-is-late-and-its-ais-fault.html) - it was expected to ship in October - because the PostgreSQL team have been spending so much of their time this year dealing with (real) vulnerability reports generated with AI assistance.

## LLM releases

The theme this month was Fable-class models - Meta AI, Gemini, and Kimi all put out models that benchmark at similar levels to Anthropic and OpenAI's current flagships.

- 6th: [Mistral Large 4: Le chonk](https://simonwillison.net/2026/Oct/6/le-chonk/) - Mistral are back in the game with a 1 trillion parameter, 52 billion active parameter model. It's pretty solid, though clearly not yet Fable-class. They released it via API on the 6th, then as open weights [on Hugging Face](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B) (albeit under a janky license that forbids "Model as a Service" use) on October 29th.
- 7th: [Claude Haiku 5.5](https://simonwillison.net/2026/Oct/7/claude-haiku-5-5/) is Anthropic's new low cost model. They fixed the pricing - it's the same price as GPT-6 Luna, 1/10th of the price of the previous Haiku.
- 12th: [Meta Muse Wonder](https://simonwillison.net/2026/Oct/12/llm-meta-ai/) (and Muse Wonder Full) are Meta AI's first Fable-class models, scoring equivalent to GPT-6.1 Sol on Artificial Analysis.
- 13th: [Gemini 4 Argon](https://simonwillison.net/2026/Oct/13/llm-gemini/) is Google Gemini's first Fable-class model. They announced an even stronger [Gemini 4 Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/) on October 28th but that one is currently only available to trusted cyber defenders so I haven't had a chance to try it yet.
- 23rd: [Kimi K3.1 Pro](https://simonwillison.net/2026/Oct/23/kimi-k31-pro/) is a soon-to-be open weights (promised by November 4th) model that also appears to be Fable-class - scoring close to Claude Opus 5.5 in various benchmarks.
- 26th: [GPT-6.1 Terra](https://simonwillison.net/2026/Oct/26/gpt-61-terra/) is OpenAI's new mid-range frontier model, which they describe as "a fast, efficient model that combines detailed visual reasoning and precise computer use alongside clearer, more natural writing".

## API credits for $100+/month subscriptions

At the start of the month, to accompany the launch of Haiku 5.5, [Anthropic announced](https://simonwillison.net/2026/Oct/7/claude-haiku-5-5/#api-credits) a new policy where anyone on a $100, $200, or $500/month subscription would get that amount of API credits made available to one of their API projects as well. These credits expire at the end of the month. This makes experimenting with and even deploying things against their APIs a much more tempting deal.

OpenAI clearly thought this was a good idea too, because they announced [effectively the same deal](https://simonwillison.net/2026/Oct/29/api-credits/) for their subscribers a few weeks later.

## What I'm using right now

Claude Opus 5.5 is my daily driver for most tasks at the moment. I've been using it with Claude Code both in the cloud and on my laptop. I've been experimenting with "Ultracode" mode, where it sets an expensive and deeply nested set of subagents to work with multiple layers of adversarial code review. A bunch of my game projects have benefited from this - a single prompt can run for 12 hours or more, with many rounds of play testing and gameplay tweaks.

I'm also using Codex, mainly with GPT-6.1 Sol and GPT-6 Astra. I love Codex Remote, which I use to run prompts on my Mac, a DGX Spark, and a Windows laptop from my phone. Testing things across all three operating systems is particularly useful.

ChatGPT "Pro" in their iPhone app remains my preferred research tool.

I'm running three personal agents at the moment - a Meta AI Muse, an OpenAI Dot, and I just got set up with Claude Duet. It's too early to call a winner between the three but I'm finding myself gravitating more towards Duet over the past few days since gaining access to it.

## My software releases

- 1st: [pwasm 0.2a0](https://github.com/simonw/pwasm/releases/tag/0.2a0) - A WebAssembly engine in pure Python, now bundling builds of MicroPython, QuickJS, and Micro QuickJS.
- 6th: [datasette-atom 0.11a0](https://github.com/simonw/datasette-atom/releases/tag/0.11a0) - fixed for Datasette>1.0a41.
- 6th: [llm-mistral 0.16](https://github.com/simonw/llm-mistral/releases/tag/0.16) - support for Mistral reasoning models such as Mistral Large 4. 
- 6th: [llm-openai-decisions 0.1a0](https://github.com/simonw/llm-openai-decisions/releases/tag/0.1a0) - LLM plugin for the OpenAI Decisions API.
- 8th: [ttok 0.4](https://github.com/simonw/ttok/releases/tag/0.4) - my token counting CLI tool: `ttok --list-models` and some smaller fixes.
- 9th: [ttok 1.0](https://github.com/simonw/ttok/releases/tag/1.0) - defaults to the tokenizer for GPT-5/GPT-6.
- 12th: [datasette-ports 0.4](https://github.com/datasette/datasette-ports/releases/tag/0.4) - Find all currently running Datasette instances and list their ports, now shows PIDs and works with latest Datasette alphas.
- 12th: [web-edit 0.1a0](https://github.com/simonw/web-edit/releases/tag/0.1a0) - a web app for editing files in a folder - I use this over Tailscale all the time.
- 12th: [llm-meta-ai 0.2](https://github.com/simonw/llm-meta-ai/releases/tag/0.2) - the new Muse Wonder models.
- 13th: [web-edit 0.1a1](https://github.com/simonw/web-edit/releases/tag/0.1a1) - "Performance optimizations, driven by the new Python 3.15 profiler".
- 13th: [llm-gemini 0.35](https://github.com/simonw/llm-gemini/releases/tag/0.35) - `gemini-4-argon`.
- 17th: [web-edit 0.1a2](https://github.com/simonw/web-edit/releases/tag/0.1a2) - "Copy to clipboard buttons, for text and images".
- 18th: [llm-echo 0.5](https://github.com/simonw/llm-echo/releases/tag/0.5) - improved debug plugin for LLM, providing an echo model.
- 18th: [llm-tools-datasette 0.1.1](https://github.com/simonw/llm-tools-datasette/releases/tag/0.1.1) - compatible with LLM 0.36.
- 31st: [datasette-llm 0.1a9](https://github.com/datasette/datasette-llm/releases/tag/0.1a9) - no longer requires you to set a default model, uses the LLM default instead.

## That's it for October!

If this newsletter was useful feel free to forward it to friends who might find it useful too, especially if they might be convinced to sign up to sponsor me for the next one!
