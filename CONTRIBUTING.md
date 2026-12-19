# Contributing to Alacrity

Thanks for taking the time to help! Please read these guidelines before opening an issue or a pull request.

## Issues

- **Use the issue template** and fill in every field we ask for.
- Write clear titles. Avoid generic ones like "Crash", "Help" or "Broken".
- Describe what you expected, what actually happened, and how to reproduce it.
- Attach logs, crash dumps or screenshots when you can. If you only have text, paste it inside triple backticks.
- Feature requests should explain the problem you want to solve, not just the solution.
- Keep discussions on topic and respectful. Russian is fine too.

## Pull requests

- **Test your changes before opening a PR.** A PR that was never run is likely to be rejected.
- Avoid the GitHub web editor for anything non-trivial - it means you could not test the code.
- Explain **why** the change is needed and **how** it works. If you cannot explain the effect, don't submit it.
- Do not copy-paste code from other projects. If the original author has something to fix, send them a PR instead.
- One logical change per commit, and squash redundant commits.
- Make sure your branch is up to date and that CI passes.
- Small "number bump" PRs (e.g. protocol numbers) without testing and explanation are closed as spam.

## Code style

- Follow the existing style of the surrounding code.
- Run a syntax check before pushing:

  ```sh
  find src scripts -name '*.php' -not -path '*/stubs/*' -print0 | xargs -0 -n1 php -l
  ```
