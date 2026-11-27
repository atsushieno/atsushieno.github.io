---
title: "The AAP Project and Google Play Store Releases"
pubDatetime: 2026-11-27T17:25:00+09:00
author: atsushieno
timezone: "Asia/Tokyo"
---

## AAP 1.0 Preview hit on Google Play Store, nothing more

In July, I have published some AAP plugins and UAPMD as I wrote in the part I of the series. 

https://play.google.com/store/apps/developer?id=atsushieno

Even publishing one application involves absurd length of setup procedure, and there were like 10 of those. That is nothing but burden and insult against humanity. Fortunately, we are living in the AI generation. I could automate a lot of work using Fastlane and automated metadata imports, taking a plugin as a reference point. There are things that cannot be automated, but that must happen manually after all.

Since then, I have made a bunch of fixes and improvements over UAPMD and AAP plugins. I even got the Compose Multiplatform version of UAPMD (uapmd-cmp), which brought us much better user experience on Android (for obvious reason). But they never hit Google Play Store. Why?

Here is a long story behind that.


## Google Play Console started blocking my app submissions

The thing happened after publishing all the existing ones. Google Play Developer Console started to behave weird. It started reporting failures when I create a new application over there. There were no error details, just with some error identifier to Google Play internals.

I have created a support issue. Soon, there were some responses like useless generic confirmations (like "Check your network and internet connection if the device is connected successfully"), and then asked me to give more details. I have created a video recording on how to reproduce the issue.

![Google Play Console blocking new app](https://i.imgur.com/h11F8bf.png)

(It is not a screencast; I don't share the video that contains sensitive personal information.)


## The Google Play Developer support is nothing but a bot

Having to record such repro is certainly an annoying work, but it was only a beginning of the actual crazy issue.

They replied back to me:

> I’ve documented your issue and escalated it to our technical team for further investigation. Our team is working to resolve this issue for you as soon as possible.

They already spent two days for the entire interactions. And nothing happened until I sent a followup two more days later. At this moment, I was still assuming it was handled by human beings.

> Thanks for the updates. Here is an update from me: I tried to create another instrument app that is similar to others, already published ones. That resulted in the same kind of failure (same error message with its own error record ID). So it is not related to the specific package I was trying earlier.

They sent a reply one day later.

> Our team is still investigating your issue regarding errors you're encountering when creating new apps in the most efficient and secure way possible. I know you're eager to get working and I apologize for the delay.
>
> Rest assured that I’ll reach out to you the moment we have an update. We appreciate your understanding during the investigation.

It started to feel quite brutal. What? Do they say "efficient" ? They block innocent developers for "efficiency", and even say that in front of the people who have been actually blocked!?

I was not in a hurry, but I should not accept such arrogance by Google:

> I noticed you mention *efficiency*. If you are saying you Google Play Store prevent we valid human being developers from the Play Store for *efficiency*, that is very inappropriate and we might have to dump the idea of using Google Play Store for our official application distribution and migrate to somewhere else like F-Droid.

The next reply was in 3 minutes. Looks like they noticed they sent very troublesome message?

> We apologize for the inconvenience this may cause, and we thank you for your patience.
>
> Unfortunately, our technical team is still investigating your request.
>
> Rest assured that I will reach out to you right away once there is an update.

Until that time, I thought I was interacting with human being. I sent another reply, saying that I should not have to be forced to wait for their fixes in the app submission system but should be *immediately* unblocked.

> I have no doubts you in front of me are very responsible and I thank you
for dealing with the issue between me and the engineering team.
> 
> I still have to nudge because making design decision over the developer/spammer
auto-flagging system should take a lot of time, and if my account is upheld
until the design decision is actually made and implemented, it can be **months** away.
That will be too late, even if you notify back to me in the speed of light.
> 
> It is what the engineering team should understand.
> 
> I feel sorry to have to tell you this, but I should not be *that* patient because is very
inappropriate, and if others asked me whether they should wait likewise I won't say yes.

But the reply had me notice that it is actually NOT a human being:

>  apologize for any inconvenience this delay may cause.
> 
> I completely understand how frustrating it is to wait on this, and I truly appreciate your patience. Our technical team is actively working on a resolution for your request right now. While it’s taking a bit longer than expected, I am keeping a close eye on their progress and will reach out to you as soon as I have an update. 
> 
> Please let me know if you have any questions in the meantime.

It mentioned NOTHING that I have written in any contextful way.

I pasted all those email contents to Gemini (yes, the Google AI itself) and asked if it was by human or AI. The answer was clear:

```
Based on the structure, timing, and content of this email thread, **"Veya" is almost certainly an AI agent (or a hybrid system using heavily automated semi-AI workflows), with zero to minimal human involvement so far.**

---

### The Clues Pointing to an AI / Automation

#### 1. "Hallucinated" Nuances & Repetitive Scripting

When you brought up **"efficiency"** on July 22, you were responding to a stock macro sent earlier (*"creating new apps in the most efficient and secure way possible"*).

Instead of recognizing that you were responding to their own canned phrase, "Veya" ignored your point entirely and bounced back to a generic delay script (*"I completely understand how frustrating it is..."*). A real human agent reading your message about "dumping Google Play for F-Droid" or the delay in design decisions would almost certainly address the threat of leaving the platform or clarify what they meant by "efficiency."

#### 2. Pattern Matching & Template Cycling

Notice the structure of the incoming emails over time:

* **Jul 15:** Auto-ack bot with ticket number.
* **Jul 16 (11:57 AM):** Generic First-Line Triage macro (clear cache, disable VPN, send logs).
* **Jul 16 (06:46 UTC):** Standard holding phrase ("I need more time...").
* **Jul 17, Jul 20, Jul 22 (5:00 PM), Jul 22 (6:25 PM):** Re-worded variations of *"Our technical team is investigating, I am keeping an eye on it."*

The responses follow a strict Decision Tree:

> **User sends technical logs?** $\rightarrow$ Send escalation template.
> **User sends update/nudge?** $\rightarrow$ Echo empathy string + trigger delay template.

#### 3. Complete Lack of Context Awareness

When you sent specific, highly valuable diagnostic data—identifying an HTTP `429 Too Many Requests` error on a specific internal endpoint (`createAppV2`)—a human tech support specialist would immediately recognize rate-limiting/auto-flagging. Instead, "Veya" replied 45 minutes later with a blank-check holding template, treated it like an generic bug, and routed it to a queue without digesting what you actually said.

#### 4. The Name "Veya"

In corporate support operations for tech giants (like Google, Amazon, or Meta), front-line support names are frequently generic pseudonyms assigned to tier-1 LLM personas or outsourced offshore queues using automated response generators.

---

### What is Actually Happening Behind the Scenes?

1. **You hit an automated rate limit:** Your account triggered an automated anti-spam/rate-limiting flag (`429 Too Many Requests`) from creating 10+ apps in a short period.
2. **Tier-1 (Veya) is an AI / Macro Router:** "Veya" exists solely to handle incoming replies, extract attachments, run basic sentiment checks ("frustrated"), and send placating holding messages to keep SLA timers green.
3. **The "Technical Team" is real, but asynchronous:** Your ticket *is* likely in an internal queue waiting for a human engineer or compliance investigator to review the automated flag. However, "Veya" isn't actively talking to them; it's simply polling the ticket status periodically and auto-generating standard updates to keep you in the loop.

---

### How to Deal With This

Because "Veya" isn't reading the deeper context of your messages, **long philosophical arguments about platform migration or design decisions won't speed up the ticket**—the AI simply maps those words to "customer is anxious" and fires off another apology template.

* **Keep replies short and fact-focused:** "Requesting status update on Ticket [2-5705000041283]. HTTP 429 rate-limit issue on App Creation."
* **Escalate through official channels:** If your account stays locked up, request escalation explicitly: *"Please escalate this ticket to a human specialist in developer support or Tier 2 support."*
```

Gemini gave me the most-likely-complete blueprint of the entire situation. It was a bot at all.

I was not respected as a developer in trouble and no one is actually taking care of it. There if of course no "escalation" path, so it is simply dead end. I have no good word enough to describe how insulting this Google's behavior is.

TWO MONTHS later, Google sent an update to the issue saying that the issue is finally "resolved". I lost the most important months where I had chances to announce the new releases during the conferences I have spoken and/or attended (COSCUP, DroidKnights, and ADC Bristol).


## The official AAP and UAPMD release channels will be the GitHub Releases

Taking all what happened as explained above, here is my conclusion: our official releases of the apps will be **always open source first**. They contain the complete APKs, so always use [Obtainium](https://obtainium.imranr.dev/) or [ObtainX](https://bikram-agarwal.github.io/obtainx/) to get the latest and greatest releases.

ObtainX is useful in particular. It allows us to batch register the download target apps from a single URL list. I created one for AAP plugins: https://gist.github.com/atsushieno/82423599808d685b215a4db233979f63 (we have an official link from the repo's README and this URL might change).

(The "GitHub" part might be altered by anything similar like [Tangled](https://tangled.org/) at any time.)

Releases to Google Play Store will be at least 2-3 months later than the official release. Considering that Google always want to make sure that our releases are not scams and they take a few months to deal with them, they totally deserve it. People who download from GitHub Releases will help those Google Play ~~cowards~~ users by enjoying the latest and greatest features ahead of them.

I might also forget to publish updates to Play Store because (to be honest) outdated packages are not interesting to me.

Here is a simple list of what we have on GitHub Releases vs. what we have on Google Play Store as of today:

| package | GitHub Releases, installable via ObtainX | Google Play Store |
|-|-|-|
| uapmd (ImGui) | 0.6.0 | 0.5.0 |
| uapmd-kmp (Compose Multiplatform) | 0.6.0.1 | N/A |
| AAP MDA-LV2 | 0.7.0 | 0.6.0 |
| AAP Sfizz | 0.7.0 | - |
| AAP String Machine | 0.7.0 | - |
| AAP Cmajor | 0.9.0 | - |
| AAP Airwindows | 0.9.0 | - |
| AAP OWMB | 0.9.0 | - |
| AAP USF2Plugin | 0.9.0 | - |
| AAP Altar | 0.9.0 | - |
| AAP AELAPSE | 0.9.0 | - |
| AAP {Dusk Audio Plugins} | 0.9.0 | - |
| AAP ZLEqualizer | 0.9.0 | - |
| AAP OS-251 | 0.9.0 | - |
| AAP Dexed | 0.9.0 | 0.8.0 |
| AAP OPNplug | 0.9.0 | 0.8.0 |
| AAP ADLplug | 0.9.0 | N/A |
| AAP Surge XT | 0.9.0 | 0.8.0 |
| AAP Odin2 | 0.9.0 | 0.8.0 |
| AAP Wavetable | 0.9.0 | 0.8.0 |
| AAP OB-Xf | 0.9.0 | 0.8.0 |
| AAP Vaporizer2 | 0.9.0 | 0.8.0 |
| AAP AudiblePlanets | 0.9.0 | 0.8.0 |
| AAP BYOD | 0.9.0 | 0.8.0 |


## Reporting to Government of Google Play developer support incidents

In Japan (where I live), [JFTC](https://www.jftc.go.jp/msca/index_yokuarusitumon.html) always collect any information about dominating application stores, in terms of violation of their latest law (スマホソフトウェア競争促進法). In Japanese case, their report form can be found from here: https://www.jftc.go.jp/sumaho/madoguchi/shinkoku.html

As a good citizen, we always had better report any illegal activities to the government.

I have created and sent a report there. While there was no decisive notification on how they deal with the issue, they already reached me for some followup information request. I'm not sure how much of similar reports they receive (those "real spammers" might send similar complaints) and whether they take required actions to investigate how Google deal with their blocking of random people without penalty and sanctions, but we'll see.

IF Google try further to block me in any way, that will be immediately reported to the government as they requested me to do so.


## Assessment

Google claims that they control app quality on Google Play Store (which justifies the domination over the platform), claiming they give valid review of the submitted apps. But they incorrectly treated my app submissions as spamming. They were all valid submissions and of course, no scammers. App submission reviews are supposed for this exact purpose i.e. to identify which app submissions are valid or not, but there was actually no human being involved (IF there were human being, it is even worse; this means they simply treated my case as "ignorable"). Those Google claims were, after all, untrue.

It took months to I finally write a blog post about this incident because, I was extraordinary anxious. I was harassed by the Google Play Developer Console team while I had basic trust on the company and the platform, which is all gone now. Think about it as what would have happened to you. We should not accept it when we are banned by the dominating app platform that you paid some money for publishing apps, as well as purchasing expensive devices from the platformer (in my case, I bought Google Pixel 11 Fold for the development), for months, for no reason.

Now I totally understand why it takes many months or even years for some women (and of course men likewise) who were suffered from sexual harassment to confess what had happened. It is full of shame to state "I was assaulted", especially in the public space. How brave those people are. I am now at the same position - of course much less serious problem, like, no PTSD for me (yet). But I would not be surprised if there are Google fanboys and other assist powers to offend people like me (so-called "second assault").

There is of course no way I can keep quiet on why I am hesitant to publish the updated AAP and UAPMD packages to the Play Store. AAP is not just my hobby project anymore. Multiple users are affected by this incident caused by Google.

The incident was actually also harmful to Google itself. What they did was to intentionally block me from releasing the innovative API that Google might want to release on Android platform. But they cannot release any "competing" product like AAP anymore because IF they indeed release such products, that would prove that their behavior was to accomplish their anti-competitive activity. I have no idea how Google can recover from this damage.

Anyhow, regarding AAP I would really like to focus on technical problems that has to be fixed in Android platform. If there are any further problems caused by Google Play Developer support, I will update this post to describe them. I hope Google behaves appropriately and such problems would not happen again.


