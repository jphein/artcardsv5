# artcardsv5 — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | InstantDB (auth, decks, cards, preferences, file storage) | real-time data and login | unclear | unclear | live | `REACT_APP_INSTANTDB_ID` (app id, build-time env) | unclear |
| vendor | Cloudinary (image delivery and URL construction) | card images | unclear | unclear | live | none in source (cloud name only) | unclear |
| vendor | The Game Crafter API (publish and status of physical decks, price lookup) | print-on-demand publishing | unclear | unclear | live | `TGC_API_KEY`, `TGC_USERNAME`, `TGC_PASSWORD` | no |
| real API | AWS Bedrock (Claude, SigV4-signed requests) | card generation ("divine" and "cast" routes) | unclear | unclear | live | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (region `AWS_REGION`, default us-west-2) | no |
| vendor | Cloudflare Worker `artcards-api` (proxy for The Game Crafter and Bedrock calls) | serverless API for the frontend | unclear | unclear | live | unclear (secrets held on the worker) | unclear |

## Where this came from

- InstantDB: `CLAUDE.md:28`, `package.json:16`, `.env.example:2`, `instant.config.ts:1`
- Cloudinary: `CLAUDE.md:30`, `src/card-table.js:10-11`, `api/gamecrafter/publish.js:69-78`
- The Game Crafter: `api/gamecrafter/publish.js:1`, `api/gamecrafter/publish.js:160-185`, `src/gamecrafter.js:1`
- AWS Bedrock: `api/generate/divine.js:44`, `api/generate/divine.js:87-88`, `api/generate/divine.js:110`, `worker/generate.js:164`, `worker/generate.js:185-186`
- Cloudflare Worker: `CLAUDE.md:84`, `wrangler.jsonc:3`, `src/generate-api.js:2`

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
