# PR #3294 validation lab

This branch is an isolated validation environment for the `v-if-else-key` changes proposed in [vuejs/eslint-plugin-vue#3294](https://github.com/vuejs/eslint-plugin-vue/pull/3294).

## What this lab checks

The GitHub Actions workflow in `.github/workflows/pr-3294-validation.yml` runs on Node.js 20, 22, and 24 and checks:

1. TypeScript types with `npm run tsc`.
2. The focused rule suite with `npx vitest run tests/lib/rules/v-if-else-key.test.ts`.
3. ESLint for the changed rule and test files.
4. Markdown lint for the rule documentation.

## Run it

- Push a commit to this branch to trigger the workflow, or
- Open the Actions tab and manually run **PR 3294 isolated validation** using `workflow_dispatch`.

## Isolation

This branch starts from the exact PR #3294 head commit used when the lab was created. It is separate from `fix/3290-duplicate-conditional-keys` and does not change the upstream repository or the pull request branch.

The lab reports actual CI results. A workflow file existing in the repository is not evidence that a run passed; check the Actions run and each job result.
