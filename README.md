# Swiggy MOM — The Proactive AI Meal Agent

> Your mom doesn't wait for you to call. Why should your food app?

---

## The One-Line Pitch

Swiggy MOM is a voice-first AI agent that calls *you* about dinner — in your real mother's voice if you want — and can place the order, walk you through cooking, or book a table, all without you ever opening an app.

---

## The Problem We're Solving

Every food app on your phone sits there waiting. You have to remember you're hungry, unlock your phone, open an app, scroll through a thousand options, second-guess yourself, give up, and order the same biryani you had yesterday.

The most basic human need — eating — has somehow become one of the most exhausting decisions of the day. Decision fatigue, repeated three times daily, 365 days a year.

Nobody has built an agent that *starts* the meal conversation, remembers what you ate yesterday, knows you're low on protein this week, and can actually go and get the food for you.

So we did.

---

## What MOM Actually Feels Like

It's 6:47 PM on a Tuesday. You're still on your laptop, finishing one last thing.

Your phone buzzes. It's a WhatsApp voice note. You tap play.

> *"Hey beta, have you thought about dinner? You had biryani yesterday and pizza the day before — you're a bit low on protein. How about paneer tikka? Want me to order it?"*

It's your mom's voice. Literally. Same warmth, same slight worry, same way she says "beta."

You hit record and reply: *"Yeah, paneer tikka sounds good."*

> *"From Chefkraft or Paradise? Chefkraft will be there in 20 minutes, Paradise has a 30% off but takes 35."*

*"Chefkraft. 8 PM though, I'm in a meeting."*

> *"Done. Order placed. See you at 8."*

You go back to your meeting. The food shows up at 8.

That's the entire interaction. No app opened. No menu scrolled. No decision made under pressure. **Hunger to food in three voice messages.**

---

## The Three Modes

MOM doesn't just order. She helps you eat — in whatever form that takes tonight.

### 🍱 Order Mode

The default. MOM suggests something based on what you've eaten lately, what you're craving, and what's actually available nearby right now. She knows the restaurants, knows the offers, knows your usual. You confirm with your voice. She places the order on Swiggy. Done.

### 👩‍🍳 Cook Mode

Some nights you want to actually cook. You tell MOM, and she:

- **Checks your kitchen** — "What do you have? Paneer? Tomatoes? I'll get the rest from Instamart."
- **Orders the missing ingredients** — they show up in 15 minutes.
- **Stays on the call while you cook** — "Heat the pan… now add cumin… 3-minute timer for the onions… how's it smelling?"

She's a sous-chef who never gets impatient and never leaves the kitchen.

### 🍽️ Dine Out Mode

Tonight you want to go out. MOM checks Dineout for offers near you, suggests a restaurant, and books the table.

> *"Farzi Café has 20% off tonight. Should I book a table for two at 8:30?"*

That's it. No browsing, no calling, no second-guessing.

---

## What Makes MOM Different

### 1. She calls you. You don't call her.

This is the inversion that changes everything. Notifications scream for attention. MOM has a conversation. At your configured time — usually around dinner — she sends a voice note asking what you're thinking for tonight. It feels like a call from family, not a ping from an app.

### 2. The voice is *actually* your mom.

If you want it to be, MOM uses 30 seconds of your real mother's voice — recorded once during onboarding — to clone how she sounds. Every voice note from then on sounds like her. The first time you hear it, something shifts in your chest. That's not a feature. That's the soul of the product.

(If you'd rather use a default warm voice, of course you can. Or a Zubin Mehta voice. Or whoever. But most people, once they try the cloned version, never go back.)

### 3. She remembers what you eat.

Every meal goes into MOM's memory — what you had, when, how much protein, how many calories. Not so she can lecture you. So she can notice things:

- *"You haven't had vegetables in three days."*
- *"You ordered Chinese four times this week — want something different?"*
- *"You're hitting your protein goal nicely this month."*

It's the kind of low-key observation a real parent makes. Not a fitness app. Not a guilt trip. Just someone paying attention.

### 4. She finishes the job.

A chatbot suggests. MOM *executes*. The order is placed. The reservation is booked. The groceries are on their way. You don't end the conversation with a to-do list — you end it with the food on its way.

---

## How a Typical Day Looks

**Morning, 9:00 AM** — silence. MOM doesn't ping you for breakfast unless you ask. (She knows you're rushing.)

**1:15 PM** — you message her: *"What should I have for lunch?"* She suggests something based on what's near your office and what you didn't eat for breakfast. You order in two messages.

**6:30 PM** — your configured ping time. You get a voice note: *"Hey, dinner thoughts? You worked out today, want some protein?"*

**6:32 PM** — you reply once. Order placed.

**8:00 PM** — food arrives. MOM doesn't bother you again unless you message her.

That's it. Three touches a day, total. Each one shorter than scrolling Swiggy for two minutes.

---

## What Lives Where (You Should Know This)

Your meal history is sensitive. What you eat, when, how much — that's personal data. So:

- **As much as possible lives on your phone.** Your meal history, your preferences, your patterns — these stay on the device. The app uses on-device intelligence (a small Gemma model running locally) to handle most reasoning without anything leaving your phone.
- **Cloud is used only when needed** — voice synthesis, placing the actual Swiggy/Instamart order, that kind of thing. The minimum data, encrypted in transit.
- **You own everything.** Export your full meal history at any time. Delete it all with one tap. No data shared with restaurants or platforms beyond what's needed to place the order.

This isn't a marketing line. It's why MOM is built on edge-first architecture from day one.

---

## Who MOM Is For

- **People who eat alone but miss being asked about dinner.** Students, young professionals, anyone living away from family. The ones who joke "I miss my mom's cooking" but really mean "I miss my mom asking about my cooking."
- **People with decision fatigue.** Founders, parents of young kids, anyone whose brain is full at 7 PM and just needs someone to *suggest something reasonable*.
- **People who want to eat better but can't be bothered to track.** MOM tracks for you. Quietly. Then nudges, gently.

We are not building a fitness app. We are not building a meal-prep service. We are building the experience of having someone who cares about whether you ate today, in software form.

---

## What MOM Will Never Be

- **A fitness coach.** No macro lectures. No "you exceeded your calorie goal." MOM observes; she doesn't grade.
- **An ad platform.** Restaurants don't pay to be suggested. The suggestion is based on what's good for you and nearby — never on who's paying.
- **A surveillance tool.** Your eating patterns are not for sale. Not now, not ever.
- **Pushy.** If you ignore three pings in a row, MOM backs off. Like a real mom would. (Well, *some* real moms.)

---
