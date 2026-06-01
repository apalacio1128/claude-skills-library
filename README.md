# Claude Skills Library

A curated collection of **138 agent skills** for [Claude Code](https://claude.com/claude-code) and Claude in Cowork. Each skill teaches Claude a specific, repeatable capability — from writing ad copy and auditing SEO to building UIs and generating images.

## How to install a skill

1. Download the skill's folder (or clone this repo).
2. Drop the folder into your skills directory:
   - **Claude Code:** `~/.claude/skills/<skill-name>/`
   - **Cowork:** add it to your skills folder the same way.
3. Start a new session. Invoke it by typing `/<skill-name>`, or just describe your task — many skills auto-trigger on the right request.

> Each skill is one folder with a `SKILL.md` (the instructions Claude reads) plus any helper scripts it needs. Keep the folder intact.

## Skills (A–Z) — 138 total

- **`ab-test-setup`** — When the user wants to plan, design, or implement an A/B test or experiment, or build a growth experimentation program
- **`ad-creative`** — When the user wants to generate, iterate, or scale ad creative — headlines, descriptions, primary text, or full ad variations — for any paid advertising platform
- **`ads`** — Comprehensive paid advertising audit and optimization for any business type
- **`ads-apple`** — Apple Search Ads (ASA) deep analysis for mobile app advertisers
- **`ads-audit`** — Full multi-platform paid advertising audit with parallel subagent delegation
- **`ads-budget`** — Budget allocation and bidding strategy review across all ad platforms
- **`ads-competitor`** — Competitor ad intelligence analysis across Google, Meta, LinkedIn, TikTok, and Microsoft
- **`ads-create`** — Campaign concept and copy brief generator for paid advertising
- **`ads-creative`** — Cross-platform creative quality audit covering ad copy, video, image, and format diversity across all platforms
- **`ads-dna`** — Brand DNA extractor for paid advertising
- **`ads-generate`** — AI image generation for paid ad creatives
- **`ads-google`** — Google Ads deep analysis covering Search, Performance Max, Display, YouTube, and Demand Gen campaigns
- **`ads-landing`** — Landing page quality assessment for paid advertising campaigns
- **`ads-linkedin`** — LinkedIn Ads deep analysis for B2B advertising
- **`ads-meta`** — Meta Ads deep analysis covering Facebook and Instagram advertising
- **`ads-microsoft`** — Microsoft/Bing Ads deep analysis covering search, Performance Max, Audience Network, and Copilot integration
- **`ads-photoshoot`** — Product photography enhancement for ad creatives using AI image generation
- **`ads-plan`** — Strategic paid advertising planning with industry-specific templates
- **`ads-tiktok`** — TikTok Ads deep analysis covering creative quality, tracking, bidding, campaign structure, and TikTok Shop
- **`ads-youtube`** — YouTube Ads specific analysis covering campaign types, creative quality, audience targeting, and measurement
- **`ai-image-generation`** — Generate AI images with FLUX, Gemini, Grok, Seedream, Reve and 50+ models via inference.sh CLI
- **`ai-seo`** — When the user wants to optimize content for AI search engines, get cited by LLMs, or appear in AI-generated answers
- **`analytics-tracking`** — When the user wants to set up, improve, or audit analytics tracking and measurement
- **`artifacts-builder`** — Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind CSS, shadcn/ui)
- **`brand-guidelines`** — Applies Anthropic's official brand colors and typography to any sort of artifact that may benefit from having Anthropic's look-and-feel
- **`canvas-design`** — Create beautiful visual art in .png and .pdf documents using design philosophy
- **`caveman`** — Ultra-compressed communication mode
- **`caveman-commit`** — Ultra-compressed commit message generator
- **`caveman-help`** — Quick-reference card for all caveman modes, skills, and commands
- **`caveman-review`** — Ultra-compressed code review comments
- **`changelog-generator`** — Automatically creates user-facing changelogs from git commits by analyzing commit history, categorizing changes, and transforming technical commits into clear, customer-f
- **`churn-prevention`** — When the user wants to reduce churn, build cancellation flows, set up save offers, recover failed payments, or implement retention strategies
- **`ckm-banner-design`** — Design banners for social media, ads, website heroes, creative assets, and print
- **`ckm-brand`** — Brand voice, visual identity, messaging frameworks, asset management, brand consistency
- **`ckm-design`** — Comprehensive design skill: brand identity, design tokens, UI styling, logo generation (55 styles, Gemini AI), corporate identity program (50 deliverables, CIP mockups), 
- **`ckm-design-system`** — Token architecture, component specifications, and slide generation
- **`ckm-slides`** — Create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies.
- **`ckm-ui-styling`** — Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual designs
- **`cold-email`** — Write B2B cold emails and follow-up sequences that get replies
- **`community-marketing`** — Build and leverage online communities to drive product growth and brand loyalty
- **`competitive-ads-extractor`** — Extracts and analyzes competitors' ads from ad libraries (Facebook, LinkedIn, etc.) to understand what messaging, problems, and creative approaches are working
- **`competitor-alternatives`** — When the user wants to create competitor comparison or alternative pages for SEO and sales enablement
- **`composio-cli`** — Help users operate the published Composio CLI to find the right tool, connect accounts, inspect schemas, execute tools, subscribe to trigger events with `composio listen`
- **`compress`** — Compress natural language memory files (CLAUDE.md, todos, preferences) into caveman format to save input tokens
- **`connect`** — Connect Claude to any app
- **`connect-apps`** — Connect Claude to external apps like Gmail, Slack, GitHub
- **`content-research-writer`** — Assists in writing high-quality content by conducting research, adding citations, improving hooks, iterating on outlines, and providing real-time feedback on each section
- **`content-strategy`** — When the user wants to plan a content strategy, decide what content to create, or figure out what topics to cover
- **`context-mode`** — Use context-mode tools (ctx_execute, ctx_execute_file) instead of Bash/cat when processing large outputs
- **`context-mode-ops`** — Manage context-mode GitHub issues, PRs, releases, and marketing with parallel subagent army
- **`copy-editing`** — When the user wants to edit, review, or improve existing marketing copy, or refresh outdated content
- **`copywriting`** — When the user wants to write, rewrite, or improve marketing copy for any page — including homepage, landing pages, pricing pages, feature pages, about pages, or product p
- **`ctx-doctor`** — Run context-mode diagnostics
- **`ctx-insight`** — Open the context-mode Insight analytics dashboard in the browser
- **`ctx-purge`** — Purge the context-mode knowledge base
- **`ctx-stats`** — Show how much context window context-mode saved this session
- **`ctx-upgrade`** — Update context-mode from GitHub and fix hooks/settings
- **`customer-research`** — When the user wants to conduct, analyze, or synthesize customer research
- **`design-md`** — Analyze Stitch projects and synthesize a semantic design system into DESIGN.md files
- **`developer-growth-analysis`** — Analyzes your recent Claude Code chat history to identify coding patterns, development gaps, and areas for improvement, curates relevant learning resources from HackerNew
- **`domain-name-brainstormer`** — Generates creative domain name ideas for your project and checks availability across multiple TLDs (.com, .io, .dev, .ai, etc.)
- **`email-sequence`** — When the user wants to create or optimize an email sequence, drip campaign, automated email flow, or lifecycle email program
- **`enhance-prompt`** — Transforms vague UI ideas into polished, Stitch-optimized prompts
- **`excalidraw-diagram`** — Create Excalidraw diagram JSON files that make visual arguments
- **`figma-use`** — **MANDATORY prerequisite** — you MUST invoke this skill BEFORE every `use_figma` tool call
- **`file-organizer`** — Intelligently organizes your files and folders across your computer by understanding context, finding duplicates, suggesting better structures, and automating cleanup tas
- **`find-skills`** — Helps users discover and install agent skills when they ask questions like "how do I do X", "find a skill for X", "is there a skill that can...", or express interest in e
- **`form-cro`** — When the user wants to optimize any form that is NOT signup/registration — including lead capture forms, contact forms, demo request forms, application forms, survey form
- **`free-tool-strategy`** — When the user wants to plan, evaluate, or build a free tool for marketing purposes — lead generation, SEO value, or brand awareness
- **`frontend-design`** — Create distinctive, production-grade frontend interfaces with high design quality
- **`humanizer`** — Remove signs of AI-generated writing from text
- **`image-enhancer`** — Improves the quality of images, especially screenshots, by enhancing resolution, sharpness, and clarity
- **`internal-comms`** — A set of resources to help me write all kinds of internal communications, using the formats that my company likes to use
- **`invoice-organizer`** — Automatically organizes invoices and receipts for tax preparation by reading messy files, extracting key information, renaming them consistently, and sorting them into lo
- **`langsmith-fetch`** — Debug LangChain and LangGraph agents by fetching execution traces from LangSmith Studio
- **`last30days`** — Deep research engine covering the last 30 days across 10+ sources - Reddit, X/Twitter, YouTube, TikTok, Instagram, Hacker News, Polymarket, Bluesky, Truth Social, web
- **`launch-strategy`** — When the user wants to plan a product launch, feature announcement, or release strategy
- **`lead-magnets`** — When the user wants to create, plan, or optimize a lead magnet for email capture or lead generation
- **`lead-research-assistant`** — Identifies high-quality leads for your product or service by analyzing your business, searching for target companies, and providing actionable contact strategies
- **`llm-council`** — Run any question, idea, or decision through a council of 5 AI advisors who independently analyze it, peer-review each other anonymously, and synthesize a final verdict
- **`marketing-ideas`** — When the user needs marketing ideas, inspiration, or strategies for their SaaS or software product
- **`marketing-psychology`** — When the user wants to apply psychological principles, mental models, or behavioral science to marketing
- **`mcp-builder`** — Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools
- **`meeting-insights-analyzer`** — Analyzes meeting transcripts and recordings to uncover behavioral patterns, communication insights, and actionable feedback
- **`nano-banana`** — Generate and edit images using Nano Banana via Gemini CLI
- **`nano-banana-2`** — Generate images with Google Gemini 3.1 Flash Image Preview (Nano Banana 2) via inference.sh CLI
- **`nano-banana-pro-prompts-recommend-skill`** — Recommend suitable prompts from 10,000+ Nano Banana Pro image generation prompts based on user needs
- **`onboarding-cro`** — When the user wants to optimize post-signup onboarding, user activation, first-run experience, or time-to-value
- **`page-cro`** — When the user wants to optimize, improve, or increase conversions on any marketing page — including homepage, landing pages, pricing pages, feature pages, or blog posts
- **`paid-ads`** — When the user wants help with paid advertising campaigns on Google Ads, Meta (Facebook/Instagram), LinkedIn, Twitter/X, or other ad platforms
- **`paywall-upgrade-cro`** — When the user wants to create or optimize in-app paywalls, upgrade screens, upsell modals, or feature gates
- **`popup-cro`** — When the user wants to create or optimize popups, modals, overlays, slide-ins, or banners for conversion purposes
- **`pricing-strategy`** — When the user wants help with pricing decisions, packaging, or monetization strategy
- **`proactive-agent`** — Transform AI agents from task-followers into proactive partners that anticipate needs and continuously improve
- **`product-marketing-context`** — When the user wants to create or update their product marketing context document
- **`programmatic-seo`** — When the user wants to create SEO-driven pages at scale using templates and data
- **`raffle-winner-picker`** — Picks random winners from lists, spreadsheets, or Google Sheets for giveaways, raffles, and contests
- **`react-components`** — Converts Stitch designs into modular Vite and React components using system-level networking and AST-based validation.
- **`referral-program`** — When the user wants to create, optimize, or analyze a referral program, affiliate program, or word-of-mouth strategy
- **`remotion`** — Generate walkthrough videos from Stitch projects using Remotion with smooth transitions, zooming, and text overlays
- **`revops`** — When the user wants help with revenue operations, lead lifecycle management, or marketing-to-sales handoff processes
- **`sales-enablement`** — When the user wants to create sales collateral, pitch decks, one-pagers, objection handling docs, or demo scripts
- **`schema-markup`** — When the user wants to add, fix, or optimize schema markup and structured data on their site
- **`self-improving-agent`** — A universal self-improving agent that learns from ALL skill experiences
- **`seo`** — Comprehensive SEO analysis for any website or business type
- **`seo-audit`** — When the user wants to audit, review, or diagnose SEO issues on their site
- **`seo-competitor-pages`** — Generate SEO-optimized competitor comparison and alternatives pages
- **`seo-content`** — Content quality and E-E-A-T analysis with AI citation readiness assessment
- **`seo-geo`** — Optimize content for AI Overviews (formerly SGE), ChatGPT web search, Perplexity, and other AI-powered search experiences
- **`seo-hreflang`** — Hreflang and international SEO audit, validation, and generation
- **`seo-images`** — Image optimization analysis for SEO and performance
- **`seo-page`** — Deep single-page SEO analysis covering on-page elements, content quality, technical meta tags, schema, images, and performance
- **`seo-plan`** — Strategic SEO planning for new or existing websites
- **`seo-programmatic`** — Programmatic SEO planning and analysis for pages generated at scale from data sources
- **`seo-schema`** — Detect, validate, and generate Schema.org structured data
- **`seo-sitemap`** — Analyze existing XML sitemaps or generate new ones with industry templates
- **`seo-technical`** — Technical SEO audit across 8 categories: crawlability, indexability, security, URL structure, mobile, Core Web Vitals, structured data, and JavaScript rendering
- **`shadcn-ui`** — Expert guidance for integrating and building applications with shadcn/ui components, including component discovery, installation, customization, and best practices.
- **`signup-flow-cro`** — When the user wants to optimize signup, registration, account creation, or trial activation flows
- **`site-architecture`** — When the user wants to plan, map, or restructure their website's page hierarchy, navigation, URL structure, or internal linking
- **`skill-creator`** — Create new skills, modify and improve existing skills, and measure skill performance
- **`skill-share`** — A skill that creates new Claude skills and automatically shares them on Slack using Rube for seamless team collaboration and skill discovery.
- **`slack-gif-creator`** — Toolkit for creating animated GIFs optimized for Slack, with validators for size constraints and composable animation primitives
- **`social-content`** — When the user wants help creating, scheduling, or optimizing social media content for LinkedIn, Twitter/X, Instagram, TikTok, Facebook, or other platforms
- **`social-media-carousel`** — Multi-slide carousel design for Instagram, LinkedIn, and Twitter/X with layout rules and hooks
- **`stitch-design`** — Unified entry point for Stitch design work
- **`stitch-loop`** — Teaches agents to iteratively build websites using Stitch with an autonomous baton-passing loop pattern
- **`supabase-postgres-best-practices`** — Postgres performance optimization and best practices from Supabase
- **`tailored-resume-generator`** — Analyzes job descriptions and generates tailored resumes that highlight relevant experience, skills, and achievements to maximize interview chances --- # Tailored Resume 
- **`taste-design`** — Semantic Design System Skill for Google Stitch
- **`template-skill`** — Replace with description of the skill and when Claude should use it
- **`theme-factory`** — Toolkit for styling artifacts with a theme
- **`twitter-algorithm-optimizer`** — Analyze and optimize tweets for maximum reach using Twitter's open-source algorithm insights
- **`ui-ux-pro-max`** — UI/UX design intelligence for web and mobile
- **`vercel-react-best-practices`** — React and Next.js performance optimization guidelines from Vercel Engineering
- **`video-downloader`** — Download YouTube videos with customizable quality and format options
- **`web-design-guidelines`** — Review UI code for Web Interface Guidelines compliance
- **`webapp-testing`** — Toolkit for interacting with and testing local web applications using Playwright

## Notes

- Provided as-is for educational use. Original `LICENSE` files are preserved in each skill's folder where present.
- Skills that call external APIs (image generation, search, etc.) need your own API keys set in your environment. Never hard-code keys into a skill.
