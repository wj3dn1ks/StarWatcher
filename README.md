# StarWatcher

> [!WARNING]
> In progress — personal project, developed publicly. Things may break from time to time.
> Nothing here is stable or ready to use yet.

## What is this?

A tool that tries to solve one problem: **You have starred so many repos and now can't keep up with them**

**Ever felt that thing?** So many quality repos that interested you, however there are too many of them - you don't have the time to watch them all.

*This repository is my solution to this problem.*

## Status

This is a temporary README. The project has just started.

- [x] WIP.

That's it. There is no installation, CLI, or reports yet.

## The plan

- [ ] Gather all crucial informations: repositories, commits, pull requests
- [ ] Extract meaningful information: were the PRs merged? Did there happen a review conversation? Does the repo even show any signs of being alive?
- [ ] Invoke LLM for the part of work that cannot be done with code: interpreting all of
that data
- [ ] Create reports (.md, .txt) with linked claims
- [ ] Send those reports to the user on Discord/Telegram
- [ ] User can choose which repositories they want to receive a report for

## The ground rules

> [!IMPORTANT]
> - The code searches for the data, while the AI interprets them;
> - Every claim refers to some **verifiable** information: a link, an identifier, a timestamp

## Intended use

- Local-only tool. This repository is not hosted anywhere.
- You download the code and run it on your own machine.
- Only public data, only through the official GitHub API, within its rate limits.
- Analysis output (e.g. a local `.md` file) stays on your machine. It is never uploaded to the project authors or any
  third party by this tool, except for: 
    - The data goes to the AI provider you configured, under your own key.
    - The report goes through Discord/Telegram if you configured it.
