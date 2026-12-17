---
name: react-bits
description: Use when building React or Next.js interfaces that need polished animated text, interactive components, micro-interactions, or animated backgrounds. Choose and integrate React Bits components with the correct JS/TS and CSS/Tailwind variant, dependencies, accessibility, and reduced-motion behavior.
---

# React Bits

A component library for animated and interactive React interfaces.

## Workflow

1. Identify the UI need and choose a component from `CATALOG.md`.
2. Check whether the target project uses JavaScript or TypeScript and plain CSS or Tailwind.
3. Inspect the selected component source and its imports before integrating it.
4. Install or implement only the required dependencies; do not add an entire library when one component is enough.
5. Respect the component's props, CSS, assets, and license notices.
6. Test responsive behavior, keyboard interaction, reduced-motion preferences, and performance.
7. Prefer lazy loading for heavy WebGL, canvas, video, or shader effects.

## Component families

- TextAnimations: animated typography, reveal effects, counters, and text motion.
- Animations: cursor effects, hover interactions, and visual motion.
- Components: cards, navigation, galleries, and interactive UI.
- Micro: buttons, toggles, indicators, and compact interactions.
- Backgrounds: animated visual backdrops and effects.

See [CATALOG.md](CATALOG.md) for the component-name index.

## Included source examples

This import contains a curated set of source examples under `src/content/`, plus project metadata and documentation. It is not a complete mirror of the upstream 10k+ file repository. Use the catalog to discover additional components; when their source is not present in this collection, obtain the component through its documented package/registry distribution or add its source and required assets with attribution.

## License

The upstream project is licensed under MIT + Commons Clause. The original license is retained in `LICENSE.md`. Review its Commons Clause restrictions and any third-party notices before redistributing, offering the collection as a service, or bundling adapted assets.
