# Homemaster Relocations case study

## About project

Homemaster Relocations ([homemasterrelocations.co.uk](https://www.homemasterrelocations.co.uk/)) is the digital home of **Homemaster Relocations**—a Shrewsbury-based removals, packing, and storage company with almost **60 years** of experience. The site positions the brand as *“the most highly rated removals company in Shropshire”*: a trusted local partner for households and businesses moving across Shrewsbury, Telford, Oswestry, Bridgnorth, Shifnal, Ludlow and the wider UK.

The live experience is built to do more than describe the company. Visitors can explore **home and commercial removals**, **packing**, and **secure storage**, browse **local coverage** across Shropshire, read **customer success stories**, check **FAQs**, and request a **bespoke quote** with move details. Smooth scrolling, sticky navigation, service carousels, animated stats, and a fully custom WordPress admin keep a busy local services brand feeling modern, trustworthy, and easy to update.

This case study describes that corporate website—the problem it addressed, how it is built, who it serves, what was delivered, and where to see it live.

## Technology stack

- **CMS & custom theme**: **WordPress** with a custom **Homemaster** parent theme (BlankSlate-based) and a **Homemaster Child** theme for all site-specific templates, meta boxes, and options
- **Custom theme layer**: Child theme modules under `inc/` for domain features (home, about, removals, commercial, packing, storage, contact, blog, policy, quote form, shared field helpers, theme options)
- **Editor experience (no page builder)**: Custom page meta boxes and Theme Options with typed fields (text, HTML titles, images, URLs, repeaters, checkboxes, colours)—marketers edit banners, services, FAQs, testimonials, and CTAs without Elementor or ACF
- **Page templates**: Dedicated templates for **Home**, **Home Removals**, **Commercial**, **Packing**, **Storage**, **About**, **Contact**, **Blog**, and **Policy / legal** pages, plus custom single-post and 404 experiences
- **Frontend UX**: Responsive UI on **Bootstrap 5.3**; **Swiper** carousels (success stories, “why Homemaster” stacked cards, reviews patterns); **Lenis** smooth scrolling; sticky header on scroll; FAQ accordion; animated counters; image marquees; scroll-to-top control
- **Motion**: **Motion One** (ESM) for page-load and scroll-triggered reveals with `prefers-reduced-motion` support
- **Typography**: Google Fonts (**Inter Tight**, **Plus Jakarta Sans**) with preconnect hints
- **Lead capture**: Custom `homemaster_quote` post type; nonce + honeypot + IP rate limiting; email notification to a configurable recipient; admin list columns for email, phone, move date, and send status
- **Hosting & delivery**: Production WordPress stack with HTTPS, media library for service imagery and maps, child-theme CSS/JS cache-busting via `filemtime` so design updates ship cleanly

## The client

**Homemaster Relocations** is a family-rooted removals and storage business based at Unit 7–8 Malehurst Industrial Estate, Minsterley, Shrewsbury (SY5 0EQ). They serve homeowners and businesses across Shropshire and nationwide, offering domestic removals, commercial / office moves, professional packing (including materials), and flexible secure storage.

Their audience includes:

- **Homeowners and families** planning a local or UK-wide move—who need clear service options, local proof, Google review trust signals, and a simple path to a free quote
- **Business owners and facilities managers** relocating offices or commercial spaces—who expect professional presentation, careful handling, and minimal downtime
- **Customers between completion dates**—who need short- or long-term storage without losing track of a trusted local mover
- **Internal staff and marketers**—who must update hero copy, service cards, FAQs, testimonials, phone numbers, and maps without waiting on a developer for every content change
- **Prospects comparing local removers**—who expect a polished, mobile-friendly site that matches “highly rated in Shropshire” positioning, not an outdated brochure brochure site

## The problem

Homemaster had decades of operational credibility and strong local reputation, but the website needed to keep pace with how modern customers choose a remover—and how the team itself maintains content.

- **Brand vs. digital gap**: The company markets itself as Shropshire’s most highly rated removals partner, yet an aging or fragmented web experience risked undercutting that premium, trust-led positioning.
- **Service storytelling hard to scale**: Home removals, commercial moves, packing, and storage each needed their own narrative pages (banner, intro, “why choose us”, care/protection modules) with consistent layout and editable content.
- **Trust signals inconsistent**: Google rating badges, review counts, and customer stories needed a clear home on the homepage—without cluttering every inner page or relying on fragile third-party embeds for core layout.
- **Quote funnel friction**: Prospects needed more than a phone number—structured quote fields (service type, from/to locations, preferred date, message) with spam protection and a place for staff to review requests in WordPress.
- **Local SEO and coverage unclear**: Shropshire towns and UK-wide reach needed visual and textual reinforcement (map, area messaging) so visitors instantly understand “local knowledge, nationwide reach.”
- **Blog and policy pages underbuilt**: Moving tips, legal pages, and long-form content needed modern listing/detail UX, sharing, and templates marketers could manage.
- **Editor and performance friction**: Heavy page builders often ship slow scripts and fight custom scroll/sticky behaviour; Homemaster needed a fast custom front end with Lenis, Swiper, and Motion—while still giving non-developers safe content controls.

Homemaster needed one modern WordPress platform—with custom templates and a first-party field system—so the team can publish services and trust content quickly, while prospects experience a site that matches the firm’s local credibility.

## The solution

- **Positioning-first homepage**: Hero for Shrewsbury / Shropshire removals with Google reviews badge, about + stats, service cards, “why Homemaster” creative slider, how-we-work steps, local expertise map, success stories carousel, get-in-touch quote form, and FAQs
- **Service page system**: Parallel templates for **Home Removals**, **Commercial**, **Packing**, and **Storage**—each with banner, intro, choose/reasons, and care modules, reusing shared contact and FAQ patterns where useful
- **About experience**: Dedicated story, choose, and why sections for brand depth beyond the homepage summary
- **Contact & map**: Contact template with embeddable Google Map and paths into the quote / call CTAs
- **Blog hub & singles**: Blog listing template with card UI and detail pages (hero, article, related posts, social share)
- **Policy / legal template**: Structured hero + content for privacy, terms, and similar pages
- **Custom field framework**: Shared sanitizers, image/URL resolvers, repeater UI, and per-template meta boxes so every section on every key page is editable in admin
- **Theme Options**: Global header/footer branding, phone and quote CTA, social links, footer menus titles, address/map/email, copyright/legal links, and a configurable 404 experience
- **Quote Requests CPT**: Front-end form posts create private-admin quote records, email the team, and surface send status—with honeypot and per-IP cooldown
- **UX polish**: Sticky navy header on scroll (full-width, matching unscrolled nav colours), mobile menu, Lenis smooth scroll, Motion reveals, counters on scroll, marquees, and responsive Bootstrap layouts
- **Asset discipline**: Parent theme CSS/JS versioned from file modification time so sticky-header, layout, and design tweaks invalidate browser cache predictably

## The results

Outcomes for a site of this type typically show up in marketing and sales operations metrics (replace with measured KPIs from analytics and the client when available):

- **Faster content velocity** for homepage sections, service pages, FAQs, testimonials, and contact details—published from WordPress without custom redeploys for every card
- **Clearer service storytelling**—home, commercial, packing, and storage presented as dedicated journeys with consistent modules and CTAs into quote/contact
- **Stronger local proof**—Shropshire coverage messaging, map visual, Google reviews badge on the homepage, and customer story slider for social proof
- **Higher-quality inbound quotes**—structured move details (service, from/to, date, message) stored in WordPress and emailed to the team with spam controls
- **Better content marketing surface**—blog listing and post templates for moving tips, plus policy pages for compliance trust
- **Premium front-end feel** matching a highly rated local brand: smooth scroll, sticky header, stacked service cards, story carousels, animated stats, and mobile-first layouts
- **Maintainable architecture**—custom child-theme modules and field helpers instead of a page-builder lock-in; design updates ship with cache-busting CSS versions

On the live product today, visitors see tangible proof of Homemaster’s focus: clear removals and storage offers, local Shropshire expertise, review-led trust, and a direct path to request a free bespoke quote or call **01743 792 229**.

## Demo

**Live product**: [https://www.homemasterrelocations.co.uk/](https://www.homemasterrelocations.co.uk/)
