# Investment Simulator

A front-end application for exploring hypothetical investment growth over time. Built with Next.js, React and TypeScript, the project combines interactive forms, a separate calculation module and data visualization to turn user-defined scenarios into month-by-month estimates.

## Features

- Configurable initial amount, monthly contributions and duration.
- CDI- and SELIC-based rate scenarios using fixed reference values.
- Optional, manually configured income-tax estimate.
- Monthly projections of contributions and estimated balances.
- Interactive area chart comparing invested capital with accumulated value.
- Results summary with Brazilian real (BRL) currency formatting.
- PNG export of the simulation summary for sharing.

The application interface is currently in Brazilian Portuguese.

## Tech stack

| Technology | Purpose |
| --- | --- |
| Next.js 15 | Application framework and routing |
| React 19 | Interactive UI and state management |
| TypeScript | Typed data models and components |
| Material UI | Form inputs, buttons and UI components |
| Recharts | Investment growth visualization |
| CSS Modules | Component-level styling |
| html-to-image | PNG export |
| ESLint | Static code analysis |

## Getting started

Install a compatible Node.js version and npm, then run:

```bash
git clone https://github.com/Tavares-Patrick/simulador-investimentos.git
cd simulador-investimentos
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. Navigate to the simulation screen, enter your assumptions and submit the form to view the results.

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production build |
| `npm run lint` | Run ESLint |

## Project structure

```text
src/
├── app/
│   ├── page.tsx
│   └── investimentos/
│       └── page.tsx
├── components/
│   ├── Form/
│   ├── ResultCard/
│   └── Chart/
└── utils/
    └── investment.ts
```

The simulation logic is separated from the presentation layer. The form collects the input, the calculation utility produces monthly results, and dedicated components render the summary and chart.

## Current limitations and future improvements

- The CDI and SELIC reference rates are hardcoded rather than retrieved from a live data provider.
- The tax model is simplified; product-specific tax treatment is not implemented.
- Fixed-rate support exists in the calculation utility but is not exposed by the current index selector.
- Improve input validation, review the tax calculation, and add automated tests for the calculation module and user flows.
- Verify navigation links and add a live demo and screenshots.

This is a software portfolio project for educational purposes. Its estimates are illustrative and are not financial advice.

## Author

**Patrick Tavares** — Front-End Developer

[GitHub](https://github.com/Tavares-Patrick) · [LinkedIn](https://www.linkedin.com/in/patrick-tavares-62046a160/) · [Portfolio / TwoT](https://twot.com.br/)
