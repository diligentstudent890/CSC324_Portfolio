+++
title = "Infrastructure"
category = "Engineering"
weight = 9
+++

## October backend startup check

> A read-only import check using Python's no-bytecode option reproduced `ModuleNotFoundError: No module named 'db'`. — [My frontend integration handoff](../../evidence/index.html#frontend-integration-md-248dc74-l5-13)

**Local development** · I directed the frontend work and kept the existing API proxy. Codex ran the build and import checks and drafted the technical handoff. Vite forwards same-origin `/api` calls to Flask. [`frontend/vite.config.js`, lines 4–13](../../evidence/index.html#frontend-vite-config-js-de3e60b-l4-13)

```js
server: {
  port: 5173,
  proxy: { '/api': env.ROOMRESERVE_API_URL || 'http://127.0.0.1:5000' },
},
```

| Tool or boundary | Project record |
| --- | --- |
| Python import check · my frontend handoff, prepared with Codex | The handoff identifies the stale repository-root calculation, the moved `db/src/queries.py` module and the working directory used for the database file. [`frontend/INTEGRATION.md`, lines 5–13](../../evidence/index.html#frontend-integration-md-248dc74-l5-13) |
| Flask startup · Mitch | The backend calculates the root from `__file__`, adds `db/src` to the import path and changes to the root before importing the query module. [`backend/src/app.py` at `ecf6d84`, lines 9–23](../../evidence/index.html#backend-src-app-py-ecf6d84-l9-23) |
| Automated build and deployment handoff | GitHub Actions runs the Vite production build. The output is `dist/`. The production host must forward `/api` to Flask. [Workflow, lines 34–43](../../evidence/index.html#github-workflows-frontend-yml-de3e60b-l18-43) · [My frontend README, lines 22–29](../../evidence/index.html#frontend-readme-md-248dc74-l22-29) |

## How I isolated the failure

A successful Vite build told me that the browser code could be bundled. It said nothing about whether Python could load the query module. Running the import check separately reproduced the failure before Flask handled a request, which let me rule out the browser proxy as its cause. I could give Mitch a failing command and the two paths involved without adding a frontend workaround for a backend startup problem.

I also learned to separate building from deploying. The workflow produces the frontend bundle. The development proxy disappears from that bundle, so the host still has to forward API requests. My release check would load a real room through the deployed address and confirm the response reaches the same list I tested locally.

## Project evidence

- [Vite development server · port and API proxy](../../evidence/index.html#frontend-vite-config-js-de3e60b-l4-13)
- [Frontend npm scripts · dev, build, test and preview](../../evidence/index.html#frontend-package-json-de3e60b-l6-11) · [build output and production proxy requirement](../../evidence/index.html#frontend-readme-md-248dc74-l22-29)
- [My October integration handoff · Python import check and startup error](../../evidence/index.html#frontend-integration-md-248dc74-l5-13)
- [Mitch’s backend branch · repository root, module search path and working directory](../../evidence/index.html#backend-src-app-py-ecf6d84-l9-23)
- [PR #23 · frontend build and real-backend browser verification](../../evidence/index.html#pr-23) · [Team AI disclosure for frontend development, Flask and CI · `README.md`, lines 163–179](../../evidence/index.html#readme-md-de3e60b-l161-179)
