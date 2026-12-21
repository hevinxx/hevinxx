# Hevin Mun [![ko](https://img.shields.io/badge/lang-ko-blue.svg)](https://github.com/hevinxx/hevinxx/blob/main/README.ko.md)

**Product Engineer | Android Software Engineer**

- **Email:** hevinxx@gmail.com
- **GitHub:** [github.com/hevinxx](https://github.com/hevinxx)
- **Blog:** [hevinxx.github.io](https://hevinxx.github.io/)

---

I studied Korean Language & Literature and Mathematics. I wrote music and fiction and dreamed of becoming an artist before I became a developer. I joined my first company as a backend engineer, moved through data engineering, and finally became an Android engineer. Outside of development, I write a newsletter that has reached 900,000 cumulative views, and I have won a boxing competition.

I have lived by "That sounds fun. Why don't I try it?" rather than "That's not something I can do." AI can now solve open math problems. Deep expertise in one field still matters, but refusing to draw a line around your own field matters more than ever. Instead of being discouraged that "AI is so good at coding," I think "Now I can do design, too," and I enjoy building all kinds of things.

I have mainly built Android apps. Now, with AI agents, I go beyond Android apps to frontend, backend, and games. And I go beyond development itself, owning problem definition and specifications through verification, release, and operations. The tools have changed. But making things is still what I enjoy most.

---

## Experience

### Babitalk Inc.

**Android Software Engineer** | May 2023 - Present

- Develop the Android app for Babitalk, a plastic surgery information platform
- Own hospital advertising products and partner-side features, including motion banner ad functionality
- Improve technical debt and architecture through initiatives such as Jetpack Compose migration and multi-module architecture
- As an AI facilitator on the company's [AI Taskforce](https://www.babitalk.team/ko/interview-ai1), validate AI tools and development methodologies first and spread them across the company. Gave internal talks including "AI Code Editor Cursor Review", "MCP Trial and Error", and "Spec Driven Development"
- Led the **Figma MCP Improvement Project** to raise AI-assisted development productivity, and took part in building an AI "Celebrity Look-alike" feature using Spec-Driven Development
- Trained non-engineering teams such as operations and QA in using AI and provided follow-up support, helping the operations team build its own internal dashboard and the QA team set up automation workflows

### Kilo Inc.

**Android Software Engineer** | Feb 2022 - Jan 2023

- Owned the full Android app as the sole Android developer for Mealigram, a diet and exercise tracking app
- Developed a feature that composes diet and exercise data into shareable images and experimentally introduced Jetpack Compose
- Received the **Google Play 2022 Best Self-Improvement App Excellence Award** during tenure
- Achieved #1 ranking on both the App Store and Google Play in Korea's diet tracking category during tenure

### Dano Inc.

**Android Software Engineer** | May 2019 - Jan 2022  
**Data Engineer** | Nov 2018 - Aug 2019  
**Backend Engineer** | Oct 2018 - Nov 2018

- Developed Android apps for the diet support apps Dano, MyDano, Dano Magazine, and the workout subscription service Danofit
- Built an internal data dashboard using an Apache Spark-based data pipeline and Zeppelin

---

## AI-Native Projects

Projects where I used AI agents as teammates and owned the entire process alone, from planning and design to implementation, testing, release, and operations, even on unfamiliar tech stacks. In each, I wrote a PRD and feature specifications first, then verified results with tests mapped to the specifications and checks in real environments.

### funfact.wiki - Card-Based Knowledge Sharing Platform

[funfact.wiki](https://funfact.wiki) | May 2026 - Present

A card-based knowledge sharing platform that combines Wikipedia-style collaboration and cross-linking with X-style feeds and short posts. Users write short knowledge cards, and tags connect related cards into a single document.

- **Planning:** Wrote the PRD, admin specification, roadmap, and QA test cases first, and developed against them
- **Full-stack implementation:** Built the wiki engine from scratch with a Next.js App Router, React, and TypeScript frontend and a Supabase backend, including Markdown card writing and editing, tag-based documents, personal collections, translation, discussion, and edit history
- **Internationalization:** Designed a data structure that links documents with the same content across languages, and operate the service in Korean and English
- **Growth and operations:** Built a content operations loop where AI proposes candidates and only human-approved content is published

### Pepper Note - Self-Hosted Newsletter and Blog-Style Archive

[peppernote.funfact.wiki](https://peppernote.funfact.wiki) | Newsletter 2023 - Present, own platform Dec 2026 - Present

A general-interest newsletter I have written steadily since 2023, with more than 200 issues, over 1,600 subscribers, and more than 900,000 cumulative views. It used to depend on an external newsletter platform (Maily); I built the features myself and migrated, cutting costs to 1/20 and creating an ecosystem where the newsletter and funfact.wiki enrich each other.

- **Planning:** Combined email delivery and a blog-style archive into one service, structured so posts and funfact.wiki cards link to each other
- **Implementation:** Synced manuscripts from my Obsidian vault to the web archive and built subscription and delivery on Amazon SES. Developed scheduled publishing and sending, test sends, dark-mode email templates, and an admin statistics page
- **Migration:** Moved subscribers, post thumbnails, and comments from the old service via export or crawling. Sent in batches starting with the most engaged subscribers to protect deliverability

### Kurtain - Selective App Feature Blocker

[Google Play](https://play.google.com/store/apps/details?id=io.hevinxx.kurtain) | May 2026 - Present

An Android app for people who don't want to doomscroll but can't delete their social apps. Instead of blocking Instagram entirely, it hides only Reels and the Explore recommendation feed.

- **Planning:** Built an app I needed myself, defining the product promise as "Block only what needs blocking, keep everything else"
- **Branding:** Expressed the app's role of giving a break from doomscrolling through the image of a cat taking a lazy stretch
- **Implementation:** Detects target UI with AccessibilityService and blocks only those areas with a system overlay. Built the app and settings screens with Kotlin and Jetpack Compose. Supports 8 languages, including Arabic RTL
- **Verification process:** Enforced TDD and documentation consistency as part of the development process through hooks that require a matching test for production code and per-feature specifications. Stated the supported range explicitly with a verification matrix by device, OS, and Instagram version

### Snow Tail - Mobile Casual Puzzle Action Game

[Google Play](https://play.google.com/store/apps/details?id=io.hevinxx.snowtail) · [App Store](https://apps.apple.com/app/id6836663697) | Jul 2026 - Present

A one-touch casual game where a snowball rolls down a mountainside, collecting colored snowballs and building a snowman whenever three of the same color line up.

- **Planning:** Wrote the PRD covering the game's vision and core loop, plus gameplay and presentation specifications, first. Designed the core mechanic: "the length of your tail is both your risk and your score multiplier"
- **Implementation:** Built the game logic and presentation in Unity
- **Assets:** Created all image assets and music with AI
- **Release:** Handled store release and launch pages such as support and privacy policy alone

### HN Summary and Translate - Hacker News Summary/Translation Automation Service

[GitHub](https://github.com/hevinxx/hn-summary-and-translate) | Oct 2025 - Present

A service that collects top Hacker News articles, summarizes and translates them, and publishes the results as RSS.

- Implemented an automation pipeline from article collection to summarization, translation, and RSS publishing
- Used AI both as a service feature (summarization and translation) and in the development process, and continue to operate it

---

## Engineering Foundation Projects

Projects where I designed and wrote the code myself before AI tools. They are where my standards for judging and verifying AI-generated code come from.

### 10p - Reading Log App

[Google Play](https://play.google.com/store/apps/details?id=io.hevinxx.one_o_p) · [App Store](https://apps.apple.com/kr/app/10p/id1671311718) | Jan 2023 - Present

- **First release (2023):** Handled planning, design, development, release, and operations alone. Developed Android and iOS apps from a single Flutter and Firebase codebase, released them on both major stores, and have operated them for more than three years
- **Foundation work (2026):** Added AI agent specifications and guidelines, static analysis, unit tests, and GitHub Actions and Xcode Cloud verification pipelines to the aging codebase before refactoring. Fixed data integrity and authentication bugs, completed a major FlutterFire upgrade, migrated to standard localization, and adopted the latest Android API level
- **New features (1.3):** Ran multiple AI agents in parallel to ship barcode book entry, a redesigned bookshelf UI, bookshelf search, streak and completion statistics, year-end reading recap cards, a memo collection view, Android and iOS home screen and lock screen widgets, and external sharing in a short time

### VisibilityTracker

[GitHub](https://github.com/hevinxx/visibility-tracker) | Open-source library | Mar 2024 - Dec 2026 (deprecated)

A Jetpack Compose library that detects whether a specific Composable has been exposed to the user above a given visibility threshold. After Compose added the official `onVisibilityChanged` API for a similar purpose, I ended support with a migration guide.

- Developed when there was no standard Compose API for measuring a banner's actual visible area in nested scroll environments
- Mathematically designed an approach to calculate visible area from layout information available in Compose
- Documented the process and limitations of defining and solving the problem before standardization on my [technical blog](https://hevinxx.github.io/%EA%B0%9C%EB%B0%9C/2024/03/02/%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C-%EC%95%B1%EC%97%90%EC%84%9C-%EC%8A%A4%ED%81%AC%EB%A1%A4-%EB%82%B4-%ED%99%94%EB%A9%B4-%EB%85%B8%EC%B6%9C-%EC%B6%94%EC%A0%81%ED%95%98%EA%B8%B0.html)

### Jetpack Compose Migration

Babitalk | 2024

- Migrated an Android View-based app to Jetpack Compose over the course of about one year
- Led the Compose conversion and refactoring of multiple features coupled with RecyclerView
- Went beyond translating existing View logic into Compose syntax by reinterpreting imperative features to fit declarative UI and functional programming

### Motion Banner

Babitalk | Sep 2023 (View), Apr-May 2024 (Compose)

A feature that increases visual attention by applying motion effects to advertising images uploaded by hospitals.

- Initially implemented by manipulating `ImageMatrix` inside a ViewHolder containing an ImageView
- Rebuilt the same feature with Jetpack Compose during the app's Compose migration
- In Compose, redesigned the feature by implementing custom `ContentScale` behavior and accounting for image loading and cache behavior

### Danofit

Dano | Jun 2021 - Sep 2021

A feature that assesses a user's fitness level through a chatbot, then provides personalized workout videos and connects progress tracking to point rewards.

- Built a rule-based conversation flow that branches based on user responses using linked lists and queues
- Developed features for delivering personalized workout videos and diet information
- Implemented a reward system that calculates workout completion based on ExoPlayer playback data and grants points

### SleeponIt

Side project | Jun 2020 - Mar 2022 (discontinued)

- A dating app for which I developed both the Flutter mobile client and a Node.js, TypeScript, and PostgreSQL-based backend
- Implemented real-time chat using Socket.IO

### Data Dashboard

Dano | Nov 2018 - Aug 2019

Non-engineering teams had to manually ask backend engineers whenever they needed user data. To remove this bottleneck, I built a dashboard that let non-engineers directly view more than 100 key graphs.

- Built an Apache Spark-based data pipeline and visualized data through Zeppelin
- Developed a custom Helium visualization library to support the required graph types

---

## Education

### Korea University

**B.A. in Korean Language & Literature / B.S. in Mathematics - Double Major** | 2012 - 2019

### Hanyoung Foreign Language High School

**Spanish Language Department** | 2008 - 2011
