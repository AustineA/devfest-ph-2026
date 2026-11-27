# Mobile App AI SDLC: DevFest Port Harcourt 2026 script

The story in one line: shipping an app takes a whole team; AI App SDLC gives a solo developer that team, as skills.

Spoken script, one section per slide (it matches the deck). _Italics_ are stage cues.

# Act 1 · Code got easy. Shipping didn’t.

## 1. Title

_[Walk to centre. Let the line sit on screen. Don’t say hello yet. Click.]_

## 2. 2016 starter pack

Quick trip back. 2016. You want to build a mobile app.

You open Eclipse… _[beat]_ and you wait. Your backend is Parse. Your “cross-platform” is Cordova, so your app is a website wearing a costume. And every answer you need is on Stack Overflow, closed as a duplicate.

Time to your first build: one weekend.

_[Let the room laugh.]_

## 3. 2026 starter pack

Now 2026. You open a terminal and type what you want. Claude Code. Codex. Gemini. The agent writes the screen, the tests, the API client.

Time to your first build: one sentence.

## 4. The gap

So writing the code got fast.

_[Click.]_

_[click]_

Shipping it didn’t.

Because shipping isn’t code. It’s a signing key you can’t find. Screenshots in every language. A store page. And a reviewer who rejects you for a rule you’ve never heard of.

## 5. Hook

_[Raise your own hand.]_ Hands up if your agent has ever sent you this.

_[Proud voice.]_ “Done! Your app is ready to ship.” With the rocket.

_[Wait for the hands.]_ Feels good, right? You close the laptop. You go to sleep.

_[click]_

Then you open the app.

_[Let them read the phone. Give it a few seconds.]_

“Welcome back, undefined.” Your balance is NaN naira. The button is leaving the screen. _[Let the laugh land.]_

The agent didn’t lie on purpose. “Done” just means “I stopped typing.” Nobody opened the app. And that’s the problem I want to fix today.

# Act 2 · The crew (examples: Last Summer)

## 6. About me

I’m Austine Amah. Senior software engineer at Breathe. Before that I founded PaperCloud, which Bumpa acquired.

Over twelve years of experience, and more than eighty apps shipped. So I’ve met that broken screen many, many times.

Today I’ll show you how I ship now, show you what it has already built, and then run it live on a game you all know.

## 7. It takes a team

Here’s what nobody tells you. Shipping an app takes a team.

Someone to test it. Someone to design the store screenshots. Someone to translate them. Someone to build the landing page. Someone to handle the release. Someone to cut the launch video. And someone to manage all of them.

_[Click.]_

_[click]_

Most of us are a team of one.

That’s why your app has been “almost ready” since March. _[Beat. You know who you are.]_

## 8. The crew, as skills

So I built the team. As skills. That’s AI App SDLC: one skill that brings a whole crew.

Let me introduce them in the order an app actually ships: plan, verify, market, ship, launch. Every example you’ll see is real, from one of my apps: Last Summer, a vintage film camera for your iPhone.

## 9. Project manager

First, the project manager. That’s app-sdlc itself.

The problem: nobody knows what’s actually done. The agent says done, you say done, and the store says no.

So it audits the project first, then runs ten gates, from signing to release. And it has one rule. _[Click.]_ No evidence, no done.

And it writes every result down. So when the laptop dies, or the light goes… _[pause for the laugh]_ the next session carries on from the same gate.

## 10. tester

Next, the tester. Argent.

Remember the broken screen? “Welcome back, undefined.” That happens because the agent never opened the app.

Argent does. It boots a simulator, opens the app, and checks it. On Last Summer it switched the editor through all eighteen languages, live, and checked every screen. Arabic, Hindi, Japanese. If a screen is broken, the tester sees it before you do.

## 11. designer

Now marketing. The designer: FrameCraft.

Store screenshots usually mean a designer, and then doing it all again for every language.

FrameCraft builds them from the real app. English, Japanese, Arabic, Hindi. Eighteen languages. And look: the people in the photos change for each market. I didn’t open Figma once.

## 12. translator

The translator. Your app shouldn’t only speak English.

The store listing, and the app itself, in every language. German. Japanese. Arabic, which flips the whole screen right to left. Same app, every market.

## 13. web developer

The web developer. No website means nobody finds you on Google.

So it builds the landing page, one for every market, built for search. lastsummer.app is live in sixteen languages. Go and look, in English or in French.

## 14. release managers

Shipping. The release managers. One for TestFlight and the App Store, one for Google Play.

This is where releases die: signing keys, version numbers, an upload error at 2 am.

Here’s my favourite. One night my agent hit a permission error, stopped, and wrote me a long report about being blocked. The working key was already on my machine. So now the rule is: try every key before you tell me you’re stuck.

Last Summer is live on the App Store. And the agent never presses the last button. I do.

## 15. video editor

And finally, launch. The video editor.

_[Let it play. It’s about 17 seconds. Say nothing.]_

A release reel, cut from the real app. No editor. No agency.

That’s the crew. One developer, a whole app team.

# Act 3 · Live: WHOT, web to Android

## 16. Today’s proof

That was Last Summer. So let’s do a new one, right here.

Who here has played WHOT? _[Hands. Smile.]_ Of course.

This is WHOT, Nigerian rules, on povimbored.com. You can play it on your phone right now. But it only lives on the web. So we’re taking it to native Android, with the whole crew. Kotlin and Jetpack Compose. A signed build, ready for the Play Store.

## 17. Starting a run

Here’s how a run starts. One install. One prompt, in plain English.

The project manager audits, shows me the plan, and asks only what’s mine to decide. Then the crew goes to work.

So let’s hit enter.

## 18. Watch the run

_[Let the 12-second cut play. It loops. It’s the signed release build on an Android emulator.]_

Before this recording, the project manager audited the web app and wrote the plan. Then the agent rebuilt every WHOT rule in Kotlin, and a test checks each one against the web version.

_[Deal]_ Now the tester opens it. Two players, me against the computer.

_[Flick]_ Flick a card up to play it. Or tap it twice.

_[General Market]_ And there it is. General market. Everybody draws. _[Let the room react.]_

_[After the video]_ That’s WHOT, native on Android, signed and ready for the Play Store. One developer. The whole crew.

# Close

## 19. Close

So that’s AI App SDLC. A project manager, a tester, a designer, a translator, a web developer, release managers and a video editor. For a team of one.

It’s open source. Install it tonight, and point it at the app that’s been “almost ready” since March.

_[Slow down.]_ Because your app isn’t done when the agent says so.

It’s done when the store says so.

_[Pause.]_ Thank you.

---
Spoken words: 1000 (about 8 min at 120 wpm), plus a 12 s demo cut and 17 s of release reel.
