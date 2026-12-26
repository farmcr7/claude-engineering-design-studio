---
name: motion-design-gsap
description: Plans and implements purposeful interface animation systems, including GSAP timelines where appropriate.
---
# Motion Design & GSAP

Every animation must communicate state, hierarchy, continuity, causality, or feedback. Define trigger, affected elements, properties, duration, easing, sequencing, interruption, exit behavior, and reduced-motion alternative.

Use GSAP only when it fits the project's stack and licensing/dependency constraints. Prefer transform and opacity for smooth motion. Scope selectors, clean up timelines on unmount, and prevent competing CSS/JS animations. Use scroll-linked motion only when it materially helps.

Honor reduced-motion preferences. Never hide essential information in animation. Test on representative devices and avoid motion for its own sake.
