# book-react-textbook-from-modern-js

Working through React textbook chapters in TypeScript benefits from self-contained project directories where each concept runs in isolation. `book-react-textbook-from-modern-js` implements three standalone exercises following the "Modern JavaScript" textbook curriculum using React 19 (`^19.3.1`), TypeScript, and Parcel 2.

## Quick Start

Each chapter is an independent directory with its own dependencies. Enter a chapter folder, install packages, and start Parcel directly on `public/index.html`:

```bash
git clone https://github.com/conao3/book-react-textbook-from-modern-js.git
cd book-react-textbook-from-modern-js/chapter4
yarn install
yarn parcel public/index.html
```

You can also launch Parcel with `npx`:

```bash
npx parcel public/index.html
```

## Preview

![Output](./img/output.gif)

## Exercises

| Directory | Topic | Key Implementation |
| --- | --- | --- |
| `chapter4` | State and props | Component state updates and prop passing |
| `chapter5` | Context API | Shared flag state via `AdminFlagProvider` |
| `chapter-a` | CSS-in-JS | Component styling with `styled-components` |

All three exercises run on React 19 (`^19.3.1`), TypeScript, and Parcel 2.

## License

Licensed under the [Apache License 2.0](LICENSE).
