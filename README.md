# Premium Engineering & Design Studio

A coordinated Claude plugin containing 18 independent skills for software engineering, product design, UI/UX, platform specialization, documentation, and testing.

## Structure
- `.claude-plugin/plugin.json` — Claude plugin manifest.
- `skills/<skill-name>/SKILL.md` — each skill is independently maintained.
- `CHANGELOG.md` — release history.

## Skills
**Coordination:** studio-director

**Engineering:** superpowers-workflow, software-architecture, senior-engineering, code-review-security, api-design, performance-optimization

**UI/UX and design:** ui-ux-pro-max, frontend-design, design-engineering, motion-design-gsap, accessibility-responsive-design, anti-ai-template-design

**Specialized delivery:** flutter-dart-engineering, rust-tauri-engineering, documentation-engineering, figma-workflow

**Quality assurance:** webapp-testing

## Design originality
Every product must earn its own visual language. Avoid defaulting to a sidebar/topbar/card-grid, generic purple-blue gradients, gratuitous glassmorphism, and excessive rounded containers. For major new products or redesigns, explore three materially different directions, justify the choice, define a project-specific design system, and perform an originality audit without sacrificing usability or accessibility.

## Updates
Each skill has its own folder and can be revised independently in this repository. A new plugin release is still required to distribute a changed version through a manually uploaded ZIP. GitHub edits do not automatically update an already uploaded Claude plugin.

## Context7
Context7 is a separate MCP integration, not one of these skills. See https://github.com/upstash/context7 and its official setup instructions.

## Boundaries
These are original workflow guides, not official Anthropic, GSAP, Figma, or third-party project releases. Skills guide model behavior; they do not guarantee flawless output, connect external accounts, replace project specifications, or substitute for tests.
