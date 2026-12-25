# Pulsus Explore for Gemini CLI

Organisational health of banks, credit unions, insurers, hospitals and government agencies, from public regulatory data.

This extension connects Gemini CLI to Pulsus Explore. It is free, needs no sign-in and only reads public figures: using it never changes, sends or buys anything.

## Install

```sh
gemini extensions install https://github.com/n1kk1andie/Pulsus-Explore-Gemini-
```

Or add the connector on its own:

```sh
gemini mcp add --transport http pulsus-explore https://explore.pulsus.tech/mcp/gemini
```

## Try asking

- How healthy are banks in Texas?
- Compare hospitals in California and Florida.

Each answer gives its reporting period and a link to the Explore page it comes from. Area figures are medians of groups. The connector gives no score or stage for a named organisation.

## What is in this repository

The extension's settings (`gemini-extension.json`) and a short note for the assistant (`GEMINI.md`). The figures and the service itself are at https://explore.pulsus.tech.

Figures are calculated by Pulsus from published data. They are not official regulatory ratings, credit ratings or investment advice.

Terms: https://explore.pulsus.tech/terms. Privacy: https://explore.pulsus.tech/privacy. Sources: https://explore.pulsus.tech/sources. Support: support@pulsus.tech.
