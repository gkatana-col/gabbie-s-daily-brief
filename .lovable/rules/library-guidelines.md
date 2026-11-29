#  Daily Brief — Guidelines

## Components

The design system exports these components — import them from `@ws-g2u9ahxdnulazzwvf5k7/235d60c0-3cfd-4adb-a826-a80f3ac11a2b` and compose them before building anything from scratch:

`AppProvider`, `AppShell`, `BridgeNowBarAdapter`, `BriefHomeWidget`, `BriefIcon`, `Button`, `CalendarCard`, `DailySummaryCard`, `DiscoverArticleView`, `DiscoverCategoryTabs`, `DiscoverFeed`, `DiscoverPreferencesProvider`, `DiscoverStoryCard`, `EveningRecapCard`, `GreetingCard`, `InsightCard`, `MockDiscoverFeedProvider`, `NewsCard`, `NowBarSync`, `PriorityCard`, `WeatherCard`, `WebNowBarAdapter`

Per-component details (import stanzas, props, variants, examples) live in `.lovable/rules/libraries/{slug}/components.md` — on disk, not auto-loaded. Read that file or the component source when the name alone isn't enough.

## Theme Files

The design system's theme is delivered through the following files. The author's original source files carry the full wiring the design system needs — variable declarations, framework-specific directives, provider objects, etc. — and are the canonical import target.

- `@ws-g2u9ahxdnulazzwvf5k7/235d60c0-3cfd-4adb-a826-a80f3ac11a2b/styles.css` (source — preferred import)
- `@ws-g2u9ahxdnulazzwvf5k7/235d60c0-3cfd-4adb-a826-a80f3ac11a2b/dist/tokens.css` (auto-generated flat list of CSS custom properties — a raw-values fallback only; does NOT carry framework-specific wiring that the source files above provide)

