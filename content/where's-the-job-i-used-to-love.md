---
author: alexandre.normand
comments: true
date: 2026-12-18
layout: post
slug: where-is-the-job-i-used-to-love
title: Where's the Job I Used to Love?
---

{{% interlude %}}
If this post feels a bit redundant with previous writings, that's because it was meant as a one-time dump/summary for me to share internally at the company I work for. I thought I'd publish it here for public consumption because I've since talked to friends outside my work place and needed a public link to share. When I use "we" inthis post, it's because the original intended audience was composed exclusively of software engineers.
{{% /interlude %}}

_In case the content does not make it obvious, the following are my own words. Involvement of machines was limited to capturing my keystrokes, transmitting bytes, storing them, rendering them back as sentences on your screen and other duties that do not involve creating imperfect-but-human stories._


In this post, I’m going over my reflection and thoughts around the work of software engineering.

Spoiler: I’m repulsed by AI and what we, as members of the tech industry, are arrogantly pushing on the world. But before we get there, I’m taking a few detours and I hope you’ll get something from tagging along. 

## Chapter 1: We’re Young and Enjoying It

We used to have fun. Way more fun. If you were doing software engineering around between 2010 and 2015 (those are approximate years based on my own personal path), it really felt like we were a bunch of geeks enjoying building stuff together. I know it will sound careless, insensitive and non-inclusive to the modern software engineer but we had things like bot plugins that existed just for doing pranks (a backdoor to messaging someone and mess with them) or using some clever heuristics to provoke laugher. We used to joke that my bot called [*youppi*](https://github.com/alexandre-normand/slackscot#create-your-own-slackscot) was the first **AAI** (***Artificial*** **A**rtificial **I**ntelligence).

That joke, while still funny, brings me back to a harsh reality today: we’re now inundated with bots that disconnect us from the human connection we so crave more than ever. And those bots are supposedly ***Actual*** **A**rtificial **I**ntelligence(side-note: it’s a little funny that this still resolves to an **AAI** acronym). 

![youppi in action](/images/youppi-working-from-home.png)

My poor little youppi runs in silence now (yes, it still runs) in an abandoned slack workspace. It never had intelligence. Its most effective and popular feature was the [finger quoter plugin](https://github.com/alexandre-normand/slackscot/blob/master/plugins/fingerquoter.go#L54) that occasionally picked a message, found a 4 letter or longer word and just repeated it back with quotes. Your friend saying *I’m working from home today* might trigger youppi to say *“working”,* *“home” or “today”*. It was sassy and made people smile. That put us in the mood to just make fun of each other and ourselves. The fact that we all knew it was random without intelligence somehow made it more fun. There was always a valid interpretation to youppi’s sassiness which I thought was a nice example of human’s creativity. youppi did not tell a story or imply anything but we’d each have our own made-up interpretation and story that we projected on to it. 

While that just sounds like I’m saying we were playing games all day, the reality was that we were just *making the work fun* and weaving that in. I remember an engineer traveling from our *other* office that sat down close to my team for a week. He also happened to be part of our slack channel. At some point, he looked at us laughing and said “how do you guys mess around and still get so much work done?”.

I don’t think it was accidental. Humor tends to enable and facilitate honest and transparent conversation. Yes, we were having fun. That made us all more connected with each other and we *cared* to be doing good work together. And we never felt the need to schedule an hour of fun on Fridays.

## Chapter 2: Business First™

Some people say it was when Elon Musk trimmed down Twitter and set the tone for getting back to your desk and stop fooling around. I don’t know how true that is but I do know that by the time I joined Datadog in 2021, people were very serious and all about business. 

*Be the change you want to see*, I told myself. So I found my people and we had fun. It wasn’t as woven into the work itself but it was fine. I swear, it was *just fine*, stop insisting. And I’m still happy to have been given the opportunity to address once and for all the gif vs jif pronunciation debate in my [Gift of Giffing presentation](https://datadog.zoom.us/rec/share/OoVyJwo8KsNWVQs8MwwOw72byBrOLskVCed7hGJOxmjlhLYOSOSrs4HsT0-Q1H5o.66IFWKoFvQeu9kbc) (fast-forward to 32m30s if you’re curious). 

Fast-forward to the day the AI crazy train started. If you remember, it was sold to us as a way to do the tedious tasks like write tests. *But* ***I*** *like writing tests*. And then we saw it go on to writing some functions. *Don’t you dare take this away from me and tell me it’s a service.*

I’m a creative person. Code is the way I channeled that creativity into a profitable income but I’m also a decent photographer too (and made some side-income back in the day) and I had dreams of being a writer when I was a kid. Generative AI came in to replace all of that fun work and, obviously, I wasn’t going to embrace that. Do you really think I’m that stupid? Ok yeah, I *have* done my share of stupid but surely this wasn’t one of them.

## Chapter 3: Confirmation

I’m fully aware of confirmation bias. But that doesn’t automatically mean that me finding confirmation that generative AI/LLMs were terrible is *wrong*. And oh boy, it wasn’t hard to find confirmation that this was not the path I wanted to be on. 
Wanna do a quick fire list of telltale signs?

- [AI companies bought antique books to ingest and train models on before destroying them](https://futurism.com/artificial-intelligence/ai-companies-destroying-rare-books). Tell that to your grandmother and see what she thinks about those boys. *Oh those naughty little thieves, get me their mother on the phone*. Yes, I imagine the grandmother having the impression that it’s brothers from the same mother.
- AI use linked to suicides, mental health issues and [correlating to psychopathy](https://futurism.com/ai-students-dark-personality). I’m no scientist and it’s definitely hot headlines to get views and ad money but it does make you wonder. 
- [People getting into romantic relationships with “an AI”](https://futurism.com/artificial-intelligence/high-schoolers-romantic-relationship-with-ai)? That one is clearly a sign that we were already craving connection. For that, I also blame social networks and the enshittification/commercialization of the internet. But this still isn’t a good next move. 
- [The US power grid is already in a state of neglect](https://www.youtube.com/watch?v=X71le3av1So) and we’ve all heard about how a [few data centers powering “AI” need as much power as some countries](https://futurism.com/science-energy/data-centers-emit-more-than-countries). 

I admit I feel cheap because it’s too easy to find confirmation that this is *not* a good idea. But I realize that if I was searching for the opposite stories, I’d find enthusiastic fans of AI as a force for abundance, unlimited leisure time, equality for all. It comes down to your own intuition. Are you feeling the wave of abundance coming for *you*? Are you feeling great with all that leisure time you’ve got now that you’ve adopted AI?

## Chapter 4: Interlude

Before going further, I’ve got a personal story to share. It’s a true story and yet, it might seem made-up to manipulate your emotions. Take it for what you will. 

In the summer of 2025, my mother was hospitalized. She was confused and unable to take care of herself. It was one day in May that she called the police to tell them her fridge was not working. And they seemed to think that the fridge was important business because they sent people to have a look and they brought her to the hospital fo examination. In case you’re wondering, no, I don’t have any details on what happened to the fridge to this day. 

A few days prior, I had texted my sister to see if she had also noticed something weird with her and, of course, she had. I had personally been worried when she had missed my daughter and then my own birthday for the first time. But my mother lives on the *other coast* so I did not really see it coming. In hindsight, he cognitive decline was slow and then very fast. We flew her here, to British-Columbia where she spent the summer with us. There’s a full episode that could be made about the adventure that was getting my mother back to our place but that’s planned for an upcoming spin-off series called *My Sister Loves Drama*. 

My mother was here and many things were difficult. So difficult. But to just pick one thing, I’ll expand on my attempting to unlock access to her utilities, bank accounts and everything else we needed to take care of all the months of neglect before her hospitalization. It’s hard to fully internalize what a tangled mess accounts and identification is until you’re confronted with a loved one that needs access to their bank account which requires a form of verification that is an email account that is behind a forgotten password with a recovery email that is behind another forgotten password which, itself has a recovery email that’s the first account. 

She had a little notebook where she kept things such as passwords. But, trying to be good with security, she wouldn’t just write username *and* passwords together. Of course not, because *that* wouldn’t be secure. So what we had was a collection of random passwords and notes along with dates of bills paid, appointments and miscellaneous unstructured data in faded pencil. 
After figuring out a rough dependency graph between accounts, I figured that getting into her hotmail account was key as it would unlock her bank account, gmail account and, transitively, a bunch more that would be recovered from those.

Evening after evening, I’d have her go through her notebook and try and identify what could be the password for her hotmail account. Here’s a reenactment:

- Mother: Dolphin120March
- Me: No
- Mother: light61god
- Me: Hum, doesn’t work
- Mother: Dolphin120March
- Me (turning back in hesitation): No luck
- Mother: light61god
- Me: Didn’t we try this one already? Nah, that’s not it.
- Mother: dog1nf1elds
- Me: Hold on. No, that’s not it either.
- Mother: light61god
- Me: No, we just tried that one.
- Mother: Are you sure? Can you try it?
- Me: Nope, that’s not it.

If you’ve never seen [Louis CK’s bit about kids asking questions](https://www.youtube.com/watch?v=vajoYW9p5l0), albeit a was a very different story, this somehow felt almost the same. It was a quick back and forth that felt to me like it would never end. Never. A few days later (I “had” a few other things to do before we could go back to unlocking her accounts), we try again.

- Mother: Dolphin120March
- Me: No, we’ve already tried this one. 
- Mother: What about light61god?
- Me: No, that’s not it

At this point, I’m not even typing anymore. 

- Mother: Dolphin121June
- Me: No, we’ve gone over that one already.

Dramatic silence.

- Me: Hold on, what did you just say? 

And that’s how we finally got the password to one account that was used as a recovery for another account which was the verification email for her bank account and many others. 

The point of this side-story is that cognition (the fancy word for using your brain) is pretty cool and we take it for granted. I don’t know how my mother got into that state. She retired and moved where she didn’t have as many friendly neighbors to socialize with. She stopped challenging herself without even realizing it. Or at least, that's my unverified hypothesis but it’s not like doctors have proposed a better one. Officially, they still don’t know. 

It’s too late for my mother now. The relationship I can have with her is weird because she confuses me for either my dead uncle or the guy that used to be her landlord. 
While I’m thankful for having had the chance to live this, however hard it was, I wouldn’t want to impose that on my wife or kids. For one, they saw my mother struggle, they tried helping and they still talk about it. It was hard for them as well and I don’t think they need to relive this again with *their* parents. I fully intend to keep learning new things and challenging my brain until I’m dead. In a way, this was her gift to me. The ghost of the future showing me what my life could be like. 

I don’t *know* that turning off our brains and delegating our work to AI agents will inevitably lead to cognitive decline as severe as what my mother has but I’m certainly not inclined to want to test that out. If there’s even a chance that it *could,* it’s enough for me to know my path.

## Chapter 5: Non-negotiables

**The treat of cognitive decline** is my first non-negotiable as it relates to support for LLMs/”AI”. Because using AI has a real chance of contributing to cognitive decline, I can’t get on board. That alone would be enough for me but I have others, if you want to hear them out. 


- **Impact on the land** (aka: “the environment”): data center build out, mining to make all the extra computing devices, new power generation. Technology has a cost and maybe it’s time to try to be more efficient with what we already have instead of devour the land for something people don’t actually want. 
- **Loss of Freedom**: We, here at Datadog, are already building systems *for machines* and *using machines* to do it. It’s not really people on the other side playing with Datadog thinking “woah, I can’t believe I get to see live profiling data for all my services. Look at how much CPU this encoder is using”. Let me repeat that: most engineers are acting as meat proxies just pushing buttons to build stuff for machines, by machines. Who’s in control? Are we becoming slaves to machines? If you know me personally, you’ll know this to be true: I’m trying to *break out* of slavery, not double-down on it.  
- **It’s not fun**: Agentic coding and AI is taking away all the fun parts of our jobs and leaving us the worst parts. 
- **It’s not smart**: It’s just a big copy-paste machine spitting our averages and assuming that what’s there is there for a reason. Generative AI is great at producing *complexity* faster but not so great at producing *value.* And because it’s able to keep building complexity more than we can, hitting the barrier of unsustainable complexity is going to hit very hard. Humans can see that something isn’t needed or doesn’t make sense anymore and question it. Keep it simple used to be a shared motto. AI just piles on more complexity without revisiting assumptions. That’s *scary*. 

There are many more reasons I don’t use AI and reject it but they’re not actually very original. If you’re curious, you might want to check out this [blog post](https://benui.ca/blog/why-i-refuse-ai/). It’s so great. He’s got it all and I agree with everything he’s compiled in his list. 

## Chapter 6: But can’t we use “AI” for some things? 

I hear from friends sometimes that it’s all about balance and that LLMs can be good at some things. While this might be true, I reject that line of reasoning because that’s how we forget to evaluate something as a whole. Especially since the technocratic side is setting the starting point for the discourse at 11. 

We’re not *just getting the one thing that AI can be good at* (code reviews, maybe?), we’re getting *the full thing*. The desolated landscapes, the compromised and more expensive power grid, the higher prices of personal computers and phones, the loss of humanity in our daily work, the intensification of manufactured loneliness.

Is getting a fancy code review tool worth it? Is losing your ability to know whether a thought or sentence is yours or just implanted by a bot worth having a job (and not even the one described in the contract you signed) for an extra year or two? 

## Status Check

As someone who has kept on doing what they were doing before the advent of AI and keeping a watchful eye, I’ve noticed patterns emerging:

- While not entirely new, I find myself more and more in meetings where I’m the dominant voice. Sometimes it feels like I'm the *only* voice and it's not because I seek the attention (although I do like entertaining people). Dare I say we're seeing some zombie meat proxies?
- I'm amazed to see engineers I used to respect unable to describe the work they've just done. I don't even mean describing the ***how*** because that wouldn't be so surprising given that agentic coding would move *that* further away from consciousness. I actually mean a failure to describe the ***what***. What it is that the feature included or did not include. 
- I don't hate my peers but I hate seeing them get worse at their job. Sometimes, I find myself discouraged and shaking my head in disbelief. I'm watching the decay, disinterest, and disengagement accelerate as the zombie looks become more prevalent. I want to see joy and life back in your eyes, friends.
## What Now?

Regardless of whether any of the upward chain realizes this or not, I'm paid to *care*. I care about doing honest, good work. I'm a good engineer with solid fundamentals but I'm no genius. My main feature is that I care about the quality of the work. When I listen to mandates and instructions about shifting our practices to an AI SDLC, I worry that this is going to get us more and more disconnected with the actual output, how features get used, how things connect together and that disconnect is just going to make it harder and harder to care about it. 

All the signals are leading me to think that I should *not* care and that, for a creative person like me, means going down a road of energy-draining busy work.  

It’s worth asking why that might seem acceptable. Who would want their workforce to risk losing all care for their work? 

It’s hard to even think of some reasonable answer but [MaddieM4 had this to say](https://raphus.social/@MaddieM4/117564805344278606):

> Something that I think finally clicked into my head about what our industry has largely become, is that complicity is literally the central thing SWEs are being paid for right now.
> It's not for skill - they don't care about atrophying that, they're trying to obviate the need for it, and it doesn't take much to function as an accountability sink. Part of the vision is that any old schmuck can be a meat puppet stamping LGTM on vibe-coded, vibe-reviewed PRs.
> What they're paying for is someone to participate in their vision of the future, even as it guts their own economic bargaining position, and a hundred facets of the commons. And a lot of people aren't in a position to say no, even to a deal as transparently rotten as that.
## What can we do? 

If some of my words resonated with you, you might wonder what's there to do. I'm going to *seed* a list of suggestions but that's where we can collectively get creative, spontaneous, courageous and all pitch in to create positive momentum. 

- Acknowledge that being critical doesn't necessarily mean that you're *negative.* We're being critical because *we care* about doing what's right and we want to fix things that are wrong. We're optimistic that others could get on board and participate in stopping us from a bleak future. 
- Don't participate in the AI sociopaths' vision of the future. If that future isn't one that you *desire*, opt-out and follow the path that inspires you. Even if it's doomed to fail, that adventure will have been your own. 
- Don't cave in to the treats of *being left behind*. If enough of us stay behind, we can carve ourselves a cozy, fun and empathic group of people that we have a great time with. 
- Most of all, do **what you think is right** and not **what you think you need to do because you don't have a choice**. Corrupting your ethics, morale and discarding your intuition is admitting defeat without fighting back. Don't wait for others to lead the way. The more of us are fighting back, the easier it is going to make it for others to join. And there are more of us than there are of them. I’ll repeat because it’s easy to forget: **There are more of us than there are of them**. 

Lastly, think of the kids. I have two of those. Call them teen or young adults. Sometimes they see the news and they tell me that they feel defeated when thinking of their future. My daughter essentially said to us on Wednesday this week “what’s the point in even trying to fight?”. It really saddened me and also got me to passionately talk about finding meaning in doing what you think is right. Life isn’t meant to be always comfortable and easy. We find meaning in doing hard things and doing what we believe in. 

I like to butcher [Charles Dickens' famous quote](https://www.goodreads.com/quotes/341391-it-was-the-best-of-times-it-was-the-worst) and just say: *The worst of times are the best of times*. And, by that, I just mean that in a few years, it’s not the times where you just cruised and did the easy thing that you’ll remember and tell stories of. It’s going to be the *hard* times. Those will be the stories worth sharing and the ones that will bring a smile and sense of a purposeful life well lived. 

----------
## Further reading
### Better blog posts from my RSS feed
- [We Need Smart People Who Give a Shit](https://violetpixel.com/blog/2026-11-17-we-need-smart-people-who-give-a-shit/)
- [Why I Refuse To Use "AI"](https://benui.ca/blog/why-i-refuse-ai/)
- [I Am an AI Hater](http://anthonymoser.github.io/writing/ai/haterdom/2025/08/26/i-am-an-ai-hater.html)
- [Faulty Towers, Vibe Sickness, and the vibe bobsled](https://dustycloud.org/blog/faulty-towers-vibe-sickness-and-the-vibe-bobsled/)
### Communities
- [Humancrafted](https://humancrafted.discourse.group/)
- [Handcrafted code](https://handcraftedcode.org/)
- [No AI webring](https://baccyflap.com/noai/)
### YouTube Channels
- [Baldur Bjarnason](https://www.youtube.com/@BaldurBjarnason): He talks about tech, AI and isn’t following the “algorithm”. 
    - [“AI” might be the end of our careers as software developers](https://www.youtube.com/watch?v=dr-Reb0VltA)
    - [Developers have been promoted into incompetence](https://www.youtube.com/watch?v=rlh0U2aHUA4)
- [Vanessa Wingårdh](https://www.youtube.com/@VanessaWing%C3%A5rdh): She does interesting research on topics that include tech and AI. It rarely feels good but she does good work even if her thumbnails are optimized for clicks. 
### Music
- [Luke Nickle](https://www.youtube.com/@LukeNickleMusic/videos): He’s a folk singer/musician writing protest songs against Big Tech and AI. 
    - [Fuck your AI](https://www.youtube.com/watch?v=Z_mzYS-ET8o)
    - [hey ai come train on this song](https://www.youtube.com/watch?v=ZBvLadXo7XA)
- [Spencer Krug’s How We Have to Live](https://www.youtube.com/watch?v=LBzxaIwKons): A track that linger’s with me when I want to hear of the struggles of living true to yourself in a world that wants to bend you a different way. 
    > **It’s how we have to live versus how we have to live with ourselves**. 
### News
- [Out of the AI Crisis Premium Newsletter](https://www.baldurbjarnason.com/2026/out-of-the-ai-crisis-halloween-sale-and-launch/): From Baldur Bjarnason listed in the YouTube channels. Delivered weekly with curated collection of contents. 
### Books
- [https://en.wikipedia.org/wiki/A_Paradise_Built_in_Hell](https://en.wikipedia.org/wiki/A_Paradise_Built_in_Hell): A beautiful book that might go even beyond what the author intended. If you fear of the industry or civilization collapsing, take comfort knowing that it could get you to experience living freely the way you’ve always meant to be.
- [The More Beautiful World Our Hearts Know Is Possible](https://charleseisenstein.org/books/the-more-beautiful-world-our-hearts-know-is-possible/): I’ve never read the book because I’m scared it doesn’t live up to the title. But I’ve listened to Charles Eisenstein talk and it’s the idea that, while we can’t laid out a concrete logical and rational plan for a dramatically better world, we all have this intuition that it is possible and if we’d just allow ourselves to follow our hearts, it could be enough. 
