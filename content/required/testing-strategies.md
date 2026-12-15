+++
title = "Testing strategies"
category = "Verification"
weight = 3
+++

## Signup boundary cases

I specified that the new password rules apply only at signup so existing accounts could still log in. I asked for a validator that we could test on its own. Codex implemented the validator and Node tests, then ran the automated and browser checks against Mitch Paiva’s backend contract. [Frontend PR #25](../../evidence/index.html#pr-25) · [`frontend/src/lib/passwordRules.js`, lines 1–41](../../evidence/index.html#frontend-src-lib-passwordrules-js-de3e60b-l1-41) · [`frontend/tests/passwordRules.test.js`, lines 12–56](../../evidence/index.html#frontend-tests-passwordrules-test-js-de3e60b-l12-56)

> an account created under the old rules could still log in with a password containing spaces. — [Verification notes from my PR #25, prepared with Codex](../../evidence/index.html#pr-25)

**Boundary-value unit test** · `frontend/tests/passwordRules.test.js`, lines 12–17 · 7, 8, 64 and 65 characters

```js
test('requires eight to sixty-four characters, inclusive', () => {
  assert.deepEqual(passwordProblems('Abcde9!'), [lengthProblem]);
  assert.deepEqual(passwordProblems('Abcdef9!'), []);
  assert.deepEqual(passwordProblems('Abcdef9!' + 'a'.repeat(56)), []);
  assert.deepEqual(passwordProblems('Abcdef9!' + 'a'.repeat(57)), [lengthProblem]);
});
```

**Coverage run** · 2026-12-09 · Codex · Node.js 24.22.3 · [de3e60b](../../evidence/index.html#commit-de3e60bd3818)

```sh
cd frontend
node --test --experimental-test-coverage \
  --test-coverage-include=src/lib/passwordRules.js \
  tests/passwordRules.test.js
```

| passwordRules.js | Result |
| --- | ---: |
| Tests passed | 5 / 5 |
| Line coverage | 100.00% |
| Branch coverage | 100.00% |
| Function coverage | 100.00% |
| Uncovered lines in this module | 0 |

**Other unit cases** · Disallowed characters (lines 19–24), individual rule failures (26–31), multiple failures in server order (33–48), and all 32 permitted symbols (50–56). [Source of the five tests](../../evidence/index.html#frontend-tests-passwordrules-test-js-de3e60b-l12-56)

**Browser check** · The checklist in `LoginPage.jsx` runs during account creation. I asked Codex to check that a new user could register and that an existing user could still log in on Mitch’s Flask branch. [Input handler at lines 225–251](../../evidence/index.html#frontend-src-components-loginpage-jsx-de3e60b-l225-251) · [PR #25 verification notes](../../evidence/index.html#pr-25)

## What the coverage number leaves out

I chose the four lengths because a single misplaced comparison can reject an allowed endpoint or accept the value just outside it. Testing one rule at a time makes the cause obvious. The combined case checks something different. When several rules fail, the first message the student sees should agree with the server’s response.

Every measured branch in `passwordRules.js` ran, but this test command deliberately leaves React and Flask outside its scope. The validator has no way to know which form is on screen. I could have broken login by calling a perfectly tested validator on both forms. That is why I paired the unit tests with the browser check for an older account. I would automate that [form-level distinction](../../evidence/index.html#signup-gate) next, keeping a single older account fixture instead of repeating every password combination in a browser.

## Project evidence

- [My PR #25 · signup rule tests and browser checks](../../evidence/index.html#pr-25)
- [passwordRules.js · six rules and passwordProblems](../../evidence/index.html#frontend-src-lib-passwordrules-js-de3e60b-l1-41)
- [passwordRules.test.js · boundary values, character classes, combined failures and symbols](../../evidence/index.html#frontend-tests-passwordrules-test-js-de3e60b-l12-56)
- [LoginPage.jsx · input handler and rendered checklist](../../evidence/index.html#frontend-src-components-loginpage-jsx-de3e60b-l225-251)
- [Team disclosure of AI assistance with frontend development and tests · `README.md`, lines 163–179](../../evidence/index.html#readme-md-de3e60b-l161-179)
