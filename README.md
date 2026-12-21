## Veryfakation — Reviewing Links Between Kulturpool and Wikidata

A review tool for proposed links between Kulturpool collection records and Wikidata, built at [Hack the Pool in Vienna](https://kulturpool.at/inhalte/hack-the-pool-2026).

A museum record might mention “Mozart”. Does that refer to Wolfgang Amadeus or Leopold? Veryfake helps reviewers check uncertain links against the original metadata.

## Review a match

1. Search for a name or term in Kulturpool.
2. Open a suggestion from the review queue.
3. Compare the original field value with the suggested Wikidata entity and the model’s explanation.
4. Approve or reject the match.
5. Explain your decision and save the review.

## How the queue works

The app reads assessments from the Kulturpool API. It flags a match when the selected model returns a decision and a valid confidence below 0.3. Both positive and negative decisions can qualify.

The search score ranks results for a query. The match score describes a candidate for a record field. Neither score controls the review queue. Missing confidence values do not qualify.

## Run locally

Use Node.js with TypeScript stripping support and npm. Live searches need access to the Kulturpool API.

```sh
npm ci
npm run dev
```

Open the local URL that Vite prints.

## Check the project

```sh
npm run check
npm test
npm run build
```

## Implementation

SvelteKit and TypeScript handle the search interface, API requests and review form. The local server saves decisions and comments in a shared JSON file. See [review storage](data/README.md) for configuration and limitations. The prototype has no user accounts or access controls. Run it locally.
