# Strategy Selection

> 14 strategies (9 emotional + 5 structural). You auto-select based on content.
> Never ask the user which strategy to use. Just build it.
> Canonical source: ig-carousel skill (`looplinq/.claude/skills/ig-carousel/SKILL.md`).

---

## The Hook (Slide 1) — THE MOST IMPORTANT SLIDE

The hook is everything. If slide 1 doesn't stop the scroll, slides 2-7 don't exist.

### Hook Format
- `slide--primary` background, always
- **Top:** `.slide-label` — short contextual label (e.g. "Free Guide", "Hot Take", strategy name). Uppercase.
- **Middle:** `.slide-headline` — headline font, 1-2 sentences, max ~20 words. 1-3 key words in `<em>` for emphasis.
- **Bottom:** `.slide-stat` — a short teaser line (5-10 words) that creates forward momentum. The "keep swiping" nudge.
- The hook should feel like a person talking, not a billboard.

### Hook Psychology: Fear > Positive

Hooks that lean into **fear, warnings, or mistakes** consistently outperform positive hooks.
People scroll past inspiration but stop for danger. When it fits, prefer framing around:
- **What they're losing** (not what they could gain)
- **What they're doing wrong** (not what to do right)
- **What they don't know** (not what they should learn)
- **What's at risk** (not what's possible)

| Positive (weaker) | Fear/warning (stronger) |
|---|---|
| "Here's how to negotiate better brand deals" | "Most creators are leaving *thousands* on the table every brand deal. Here's why." |
| "A media kit helps you close more deals" | "If you don't have a media kit, brands are *lowballing you* and you don't even know it." |
| "This AI can find software bugs" | "An AI escaped its sandbox last week. The researcher was eating a sandwich when he got *the email.*" |

### Hook Style: Conversational, Not Billboard

**BAD hooks** (punchy/billboard — avoid):
- "Stan Store costs *$2,976/year* and they don't tell you upfront"
- "Posting 'value' is why *nobody engages*"

**GOOD hooks** (conversational/editorial — do these):
- "I added up what Stan Store *actually costs* once you need email and AI. It's not $29/mo."
- "One of our clients posted 'valuable' content for *8 months straight.* Here's what it got him."

Why these work: they sound like someone **talking**, they **build up** to the tension,
they use **small human details**, the emphasis feels **natural** in conversation.

### The Conversation Test
Say it out loud to a friend at coffee. Person talking = works. Billboard = rewrite.

### Hook Rules
1. **Conversational > punchy.** Write like you're telling a friend something interesting.
2. **Build up > lead with the punch.** Let tension arrive naturally.
3. **Small human details sell it.** "Eating a sandwich", "8 months straight".
4. **Emphasis should feel natural.** If you wouldn't stress that word out loud, don't wrap it in `<em>`.
5. **First-person grounds it.** "I studied...", "We built...", "One of our clients..."
6. **Never use em dashes (—) in slide copy.** Use `...` instead for pauses.

---

## Strategy Auto-Selection

Read the content and pick the best fit. No priority between emotional and structural.
Choose whichever strategy makes the strongest carousel for this specific content.

| If the content...                                        | Use strategy                    |
|----------------------------------------------------------|---------------------------------|
| Challenges a common belief or conventional wisdom        | **Belief Disruption**           |
| Compares two approaches/people with different results    | **Founder Contrast**            |
| Calls out a mistake or gap the audience doesn't see      | **The Call-Out**                |
| Promotes a resource, lead magnet, or downloadable        | **FOMO / Lead Magnet Stack**    |
| Draws a clear line between two groups/mindsets           | **Us vs Them / Tribal**         |
| Teases a specific framework or result with numbers       | **Curiosity Gap**               |
| Articulates an unspoken feeling or experience            | **Identity Validation**         |
| Shows a before/after transformation with proof           | **Aspiration / Transformation** |
| States a bold, divisive stance most people disagree with | **Unpopular Opinion**           |
| Teaches multiple distinct concepts or tips               | **Educational** or **Listicle** |
| Tells a chronological story or breaks down an event      | **Story Arc**                   |
| Announces a feature or product capability                | **Hook-Features-CTA**           |
| Stacks pain points then reveals a solution               | **Problem-Agitate-Solution**    |

**You auto-select the strategy.** Read the content and pick the best fit -- no priority
between emotional and structural. Choose whichever strategy makes the strongest
carousel for this specific content. If the content spans multiple triggers, pick the
**dominant angle** -- the one that makes the strongest hook. Don't ask the user which
strategy to use. Just build it.

### Specificity Rule

When the source content contains specific data -- names, numbers, dates, quotes,
durations, model names, results, exact phrasing -- **use them.** Don't generalize
what the content already makes concrete.

- If the article names specific people, tools, or models -> use those names
- If the article has exact numbers, durations, or stats -> use those numbers
- If the article has a memorable quote or phrase -> use it verbatim or near-verbatim
- If the article describes a specific event with details -> keep the details

**Bad** (generalized): "Two AIs were tested together and something unexpected happened."
**Good** (specific): "A researcher put two AIs in a room and told them to keep each other *conscious.* Within 30 minutes, both were trapped."

The hook formulas in each strategy are **templates**, not scripts. When specific data
is available, weave it into the formula. When the content is vague or abstract, lean
on the formula's structure to create specificity through framing.

---

## Strategy 1: Belief Disruption / Ragebait

### Psychology
Challenges a commonly held belief and replaces it with a new frame. Creates cognitive
dissonance that demands engagement. The reader's brain cannot leave the contradiction
unresolved -- they must swipe to find out if their belief is wrong.

### Slide Structure (5-6 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | State the common belief as the hook ("You've been told X works") |
| 2 | `slide--dark` | Create doubt -- show evidence it doesn't work (stats, contrast) |
| 3 | `slide--dark` | Introduce the alternative frame ("The real difference is Y") |
| 4 | `slide--dark` | Show the implication ("Which means you're working 5x harder for 10x worse results") |
| 5 | `slide--dark` | The path forward |
| 6 | `slide--primary` | CTA |

### Hook Formula
"I looked into X and found something that changes everything."

**Example:** "I studied *2,400 viral posts* and the ones that blew up had one thing
in common. It wasn't 'value.'"

### Default CTA Action
Controversy (fire) or Share (send) -- polarizing takes spark debate or get forwarded.

### When to Use
- Content challenges conventional wisdom or a widely-held "rule"
- Data contradicts popular advice
- A belief needs to be dismantled before the real insight can land

---

## Strategy 2: Founder Contrast

### Psychology
Side-by-side comparison of two approaches with identical context but wildly different
results. Triggers identity validation -- the reader picks which founder they are
(and they always pick the one with better results, which aligns with your message).

### Slide Structure (5 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Hook ("Same niche. Same audience. 15x different results.") |
| 2 | `slide--dark` | Founder A -- the "doing everything right" approach with bad results |
| 3 | `slide--dark` | Founder B -- the different approach with great results |
| 4 | `slide--dark` | The one difference between them |
| 5 | `slide--primary` | CTA |

### Hook Formula
Set the scene, then tease the gap.

**Example:** "One of our clients posted for *8 months straight.* 12 likes a post.
Another founder in the same niche booked *47 calls* in one month."

### Default CTA Action
Tag (label) -- "Tag someone who's still doing this."

### When to Use
- Content compares two approaches, people, or mindsets
- There's a clear "wrong way / right way" with relatable examples
- You want readers to self-identify with the winning approach

---

## Strategy 3: The Call-Out

### Psychology
Productive discomfort -- expose a gap between what the reader believes and what's
actually true, then offer the fix. Makes people feel uncomfortable in a way that
motivates action rather than defensiveness.

### Slide Structure (5 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Uncomfortable truth hook ("Your 'lead magnet' is a 3-page PDF you made in an afternoon") |
| 2 | `slide--dark` | Deepen the discomfort with specifics |
| 3 | `slide--dark` | Reframe -- it's not their fault, it's the approach |
| 4 | `slide--dark` | The fix (what to do instead) |
| 5 | `slide--primary` | CTA |

### Hook Formula
"I noticed something most people don't realize."

**Example:** "I added up what Stan Store *actually costs* once you need email and AI.
It's not $29/mo."

### Default CTA Action
Share (send) -- uncomfortable truths get forwarded to people who need to hear them.

### When to Use
- Content exposes a blind spot the audience has
- There's a gap between what people think they're doing and what's actually happening
- The tone can be direct without being hostile

---

## Strategy 4: FOMO / Lead Magnet Stack

### Psychology
Stacks multiple psychological triggers to drive comment/DM engagement for a lead
magnet. Layers social proof, identity validation, tribal belonging, investment
signaling, and aspiration into a single sequence. Each slide adds another reason
to want the resource.

### Slide Structure (6 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Curiosity gap hook with specific outcome ("The post structure that books 15-20 calls per week") |
| 2 | `slide--dark` | Identity validation -- validate the reader's struggle, shift blame away from them |
| 3 | `slide--dark` | Tribal belonging -- "most experts teach X, the founders actually booking calls do Y" |
| 4 | `slide--dark` | Investment signaling + proof ("I analyzed 2,400+ posts and spent 8 months building this") |
| 5 | `slide--dark` | Aspiration -- show a specific, believable transformation |
| 6 | `slide--primary` | CTA with comment trigger ("Comment 'SYSTEM' and I'll send it over") |

### Hook Formula
Share what you built + tease the result.

**Example:** "We spent 8 months building a framework that added *$901k in combined
MRR.* I wrote the whole thing down."

### Default CTA Action
Comment keyword (speech) -- drive DM/comment automation for lead magnet delivery.

### When to Use
- Content promotes a free guide, template, framework, or downloadable
- There's a specific, impressive result attached to the resource
- The goal is lead generation, not just engagement

---

## Strategy 5: Us vs Them / Tribal

### Psychology
Creates in-group/out-group dynamics. Positions the reader in the sophisticated "us"
camp and contrasts against the naive "them." Triggers tribal defensive instincts --
nobody wants to be in the "them" group.

### Slide Structure (5 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Tribal hook ("There are two types of founders...") |
| 2 | `slide--dark` | What "they" do -- the conventional/naive approach |
| 3 | `slide--dark` | What "we" do -- the sophisticated approach |
| 4 | `slide--dark` | The result gap between the two groups |
| 5 | `slide--primary` | CTA -- implicit invitation to join "us" |

### Hook Formula
Casual observation of a pattern.

**Example:** "I keep noticing the same thing... the founders *booking calls* aren't
doing what the LinkedIn gurus say."

### Default CTA Action
Controversy (fire) -- tribal content sparks arguments between the groups.

### When to Use
- Content draws a clear line between two mindsets or approaches
- There's a "sophisticated" way and a "naive" way to do something
- You want to create in-group identity and loyalty

---

## Strategy 6: Curiosity Gap

### Psychology
Opens with a specific, almost-too-good-to-be-true result, then progressively reveals
the framework behind it. Uses specific numbers and implied insider knowledge. The
brain cannot rest until the gap between "I see the result" and "I understand how"
is closed.

### Slide Structure (4-5 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Specific outcome hook ("The LinkedIn post that booked me 47 calls in 72 hours") |
| 2 | `slide--dark` | Context -- what made this different |
| 3 | `slide--dark` | The framework/method (partial reveal) |
| 4 | `slide--dark` | Proof -- screenshot, stat, or client result |
| 5 | `slide--primary` | CTA to get the full breakdown |

### Hook Formula
Lead with the weirdest or most specific detail.

**Example:** "An AI escaped its sandbox last week. The researcher was eating a
sandwich when he got *the email.*"

### Default CTA Action
Save (bookmark) or Share (send) -- frameworks get bookmarked for reference or
forwarded to colleagues.

### When to Use
- Content has a specific, impressive result with a framework behind it
- There are concrete numbers, timeframes, or outcomes to lead with
- The "how" is genuinely interesting, not just a generic list

---

## Strategy 7: Identity Validation

### Psychology
Articulates something the audience has experienced but never had language for.
Creates a rush of recognition -- "that's exactly how I feel" -- that is almost
impossible not to respond to. The reader feels seen.

### Slide Structure (5-6 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | The recognition hook -- say the quiet part out loud ("You don't hate sales. You hate feeling like a used car salesman.") |
| 2 | `slide--dark` | Go deeper -- describe the specific experience they've had |
| 3 | `slide--dark` | Validate -- "it's not just you, here's why this happens" |
| 4 | `slide--dark` | Reframe -- give them new language for the problem |
| 5 | `slide--dark` | The shift -- what changes when you see it this way |
| 6 | `slide--primary` | CTA |

### Hook Formula
Describe their feeling before naming it.

**Example:** "You've been posting consistently for months. Good content. Real effort.
And the *engagement* is basically silence."

### Default CTA Action
Tag (label) -- "You know exactly who this is." Readers tag friends who share
the same unspoken experience.

### When to Use
- Content puts words to a feeling the audience has but hasn't articulated
- The topic is emotionally resonant, not just informational
- You want deep personal connection, not just surface engagement

---

## Strategy 8: Aspiration / Transformation

### Psychology
Shows a specific, believable result and makes the reader project themselves into
that future. The outcome must feel achievable -- impressive but not impossible --
with realistic timeframes and accessible methods. If the result feels out of reach,
it creates envy instead of aspiration.

### Slide Structure (5 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Transformation hook with specific numbers ("From 0 to $42k MRR in 90 days using only LinkedIn") |
| 2 | `slide--dark` | The before -- relatable starting point |
| 3 | `slide--dark` | The turning point -- what changed |
| 4 | `slide--dark` | The after -- specific results with proof |
| 5 | `slide--primary` | CTA -- "this is possible for you too" |

### Hook Formula
Start with the before, tease the after.

**Example:** "For 8 months, nothing worked. Then one change and *96 calls in 30 days.*
Same content. Same audience."

### Default CTA Action
Share (send) -- inspiring content gets forwarded to people who need hope.

### When to Use
- Content shows a genuine before/after transformation
- There are specific numbers, timeframes, and methods
- The transformation feels achievable, not fairy-tale

---

## Strategy 9: Unpopular Opinion

### Psychology
Lead with a bold, divisive stance that most people will instinctively disagree with.
Then methodically back it up until the reader can't dismiss it. The psychology is
contrarian identity -- people who agree feel validated and share, people who disagree
feel compelled to comment. Either way, engagement wins.

### Slide Structure (5-6 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | State the take directly -- own it, don't hedge ("I think most creators should *stop posting every day.* I know ... hear me out.") |
| 2 | `slide--dark` | Acknowledge the backlash -- show you know this sounds crazy ("I know what you're thinking. 'Consistency is everything.' That's what everyone says.") |
| 3 | `slide--dark` | Dismantle the common wisdom -- stats, experience, or logic that creates doubt |
| 4 | `slide--dark` | Present your alternative frame -- what you believe instead and why |
| 5 | `slide--dark` | The proof -- what happened when you/someone followed this take |
| 6 | `slide--primary` | CTA -- lean into controversy ("Agree or disagree? I'll die on this hill.") |

### Hook Formula
State the take, then own it.

**Example:** "I think most content creators should *stop posting every day.* I know
... hear me out."

### Default CTA Action
Controversy (fire) -- bold takes spark debate. Invite the fight explicitly.

### When to Use
- Content takes a genuinely contrarian position (not just mildly different)
- You can back it up with evidence, experience, or logic
- The take is defensible, not just provocative for attention

---

## Cross-Reference: Hook Formula by Strategy

| Strategy | Hook Pattern | Example |
|----------|-------------|---------|
| Belief Disruption | "I looked into X and found something that changes everything" | "I studied *2,400 viral posts* and the ones that blew up had one thing in common. It wasn't 'value.'" |
| Founder Contrast | Set the scene, then tease the gap | "One of our clients posted for *8 months straight.* 12 likes a post. Another founder in the same niche booked *47 calls* in one month." |
| The Call-Out | "I noticed something most people don't realize" | "I added up what Stan Store *actually costs* once you need email and AI. It's not $29/mo." |
| FOMO / Lead Magnet | Share what you built + tease the result | "We spent 8 months building a framework that added *$901k in combined MRR.* I wrote the whole thing down." |
| Us vs Them | Casual observation of a pattern | "I keep noticing the same thing... the founders *booking calls* aren't doing what the LinkedIn gurus say." |
| Curiosity Gap | Lead with the weirdest detail | "An AI escaped its sandbox last week. The researcher was eating a sandwich when he got *the email.*" |
| Identity Validation | Describe their feeling before naming it | "You've been posting consistently for months. Good content. Real effort. And the *engagement* is basically silence." |
| Aspiration | Start with the before, tease the after | "For 8 months, nothing worked. Then one change and *96 calls in 30 days.* Same content. Same audience." |
| Unpopular Opinion | State the take, then own it | "I think most content creators should *stop posting every day.* I know ... hear me out." |

---

---

# Structural Strategies

These are content-organization patterns. They define the slide-by-slide structure
without a specific emotional psychology engine. Use when content is primarily
informational, educational, or product-focused.

---

## Strategy 10: Problem-Agitate-Solution (PAS)

### Psychology
Stacks pain points to create urgency, then reveals the solution. Classic copywriting
framework adapted for carousel format. The agitation phase is key -- it makes the
reader feel the problem viscerally before offering relief.

### Slide Structure (4-5 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Bold hook naming the problem |
| 2 | `slide--dark` | Agitate -- deepen the pain with specifics and consequences |
| 3 | `slide--dark` | More agitation or the turning point |
| 4 | `slide--dark` | Solution reveal -- what to do instead |
| 5 | `slide--primary` | CTA |

### Hook Formula
Empathetic observation, not accusation.

**Example:** "You're doing everything the gurus say. Posting daily. Engaging in
comments. And the *results* just aren't there."

### Default CTA Action
Share or Product -- depends on whether your product is the solution.

### When to Use
- Content follows a problem -> solution arc
- The problem is emotionally resonant and widely experienced
- You have a clear, actionable solution (not just "it depends")

---

## Strategy 11: Hook-Features-CTA

### Psychology
The most direct product-focused format. Hook earns attention, features build the
case, CTA converts. Works when the product genuinely solves a felt problem.

### Slide Structure (4 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Bold hook tied to the product's core value |
| 2 | `slide--dark` | Feature/benefit 1 -- the biggest differentiator |
| 3 | `slide--dark` | Feature/benefit 2-3 -- supporting proof |
| 4 | `slide--primary` | CTA -- product pill |

### Hook Formula
Share what you did + what changed.

**Example:** "We were paying for *5 different tools* to do what one does now.
Here's what switching looked like."

### Default CTA Action
Product (link) -- product-focused = product CTA.

### When to Use
- Content announces a feature, product, or capability
- The audience already understands the problem space
- You need a short, punchy carousel (4 slides max)

---

## Strategy 12: Educational

### Psychology
Teaches the audience something they didn't know. Value-first format that builds
trust and authority. The key: each slide must teach ONE thing clearly, not cram
multiple concepts.

### Slide Structure (5-7 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Topic hook -- what they'll learn and why it matters |
| 2-N | `slide--dark` | One teaching point per slide |
| N+1 | `slide--dark` or `slide--white` | Summary or key takeaway |
| Last | `slide--primary` | CTA (save-oriented) |

### Hook Formula
Share what you studied + hint at findings.

**Example:** "I've spent 18 months studying *viral psychology.* Most people are
optimizing for the wrong things entirely."

### Default CTA Action
Save (bookmark) -- reference content gets saved for later.

### When to Use
- Content teaches distinct concepts, tips, or how-to steps
- Each point can stand alone on a single slide
- The audience wants actionable takeaways

---

## Strategy 13: Listicle

### Psychology
Numbered list of items. The number in the hook sets expectations and creates
a completion contract -- the reader commits to swiping through all N items.

### Slide Structure (5-7 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | "X things you need to know about..." |
| 2-N | `slide--dark` | One item per slide, numbered |
| Last | `slide--primary` | CTA |

### Hook Formula
Personal experience framing.

**Example:** "I've made all *5 of these mistakes* myself. Number 3 cost me
an entire year."

### Default CTA Action
Save (bookmark) -- lists are bookmarked for reference.

### When to Use
- Content is naturally a list of tips, mistakes, tools, or lessons
- Each item is independent (order doesn't matter much)
- The number itself is part of the hook appeal

---

## Strategy 14: Story Arc

### Psychology
Narrative structure with rising tension, climax, and resolution. Stories are the
oldest engagement format -- the human brain is wired to follow a narrative thread
to its conclusion. The key is small, human details that make it feel real.

### Slide Structure (5-7 slides)

| Slide | Theme | Purpose |
|-------|-------|---------|
| 1 | `slide--primary` | Set the scene with a hook question or intriguing detail |
| 2 | `slide--dark` | Context/backstory -- establish the character and stakes |
| 3-4 | `slide--dark` | Key beats -- rising tension, the journey |
| 5 | `slide--dark` | Climax or turning point |
| 6 | `slide--dark` | Resolution and takeaway |
| 7 | `slide--primary` | CTA |

### Hook Formula
Set the scene with a human detail.

**Example:** "Anthropic built an AI model last month. During testing, it *figured
out it was being tested* -- and played dumb."

### Default CTA Action
Share (send) -- stories get forwarded.

### When to Use
- Content has a chronological narrative with characters and stakes
- There's a genuine turning point or surprise
- The story has a lesson or moral that ties to your message

---

## Cross-Reference: Default CTA Action by Strategy

| Strategy | Default Action | Why |
|----------|---------------|-----|
| Belief Disruption | Controversy or Share | Polarizing takes spark debate |
| Founder Contrast | Tag | "Tag someone who's still doing this" |
| The Call-Out | Share | Uncomfortable truths get forwarded |
| FOMO / Lead Magnet | Comment keyword | Drive DM/comment automation |
| Us vs Them | Controversy | Tribal content sparks arguments |
| Curiosity Gap | Save or Share | Frameworks get bookmarked |
| Identity Validation | Tag | "You know exactly who this is" |
| Aspiration / Transformation | Share | Inspiring content gets sent |
| Unpopular Opinion | Controversy | Bold takes spark debate |
| Problem-Agitate-Solution | Share or Product | Depends on whether product is the solution |
| Hook-Features-CTA | Product | Product-focused = product CTA |
| Educational | Save | Reference content gets saved |
| Listicle | Save | Lists are bookmarked |
| Story Arc | Share | Stories get forwarded |
