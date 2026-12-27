# skills

Agent skills for software engineering: planning, building, reviewing and shipping code with any coding agent.

They generally assume you're using [T3 Code](https://github.com/pingdotgg/t3code), since many of them rely on its features, such as delegating work to other agents and models.

## Skills

| Skill | What it does | Also needs |
| ----- | ------------ | ---------- |
| [`orchestrate-ticket`](#orchestrate-ticket) | Takes a Linear ticket to a reviewed pull request using implementer and reviewer agents. | Linear, GitHub, `review-ticket` |
| [`review-ticket`](#review-ticket) | Reviews a ticket's changes on three axes: Spec, Standards and Correctness. | Nothing |

## Install

```sh
npx skills add wessankey/skills
```

This asks which skills to install and for which agents. Useful options:

```sh
npx skills add wessankey/skills --skill review-ticket   # install one skill
npx skills add wessankey/skills --global                # install for every project
npx skills update                                       # get the latest versions
```

## Use

Call a skill by name, followed by any arguments. The examples use `/`; some agents use a different prefix, such as `$` in Codex. Agents can also pick up some skills on their own when a request fits.

### orchestrate-ticket

```
/orchestrate-ticket ENG-123
/orchestrate-ticket ENG-123, implement with Sonnet, review with Opus and Gemini, Gemini on security
```

Run it in a thread for the repo you're working on. It shows you a plan and waits for approval, which authorizes commits, a push, a PR and ticket updates. You do the merge.

Models are optional; see the [defaults](skills/orchestrate-ticket/SKILL.md#defaults). It only runs when you call it by name.

### review-ticket

```
/review-ticket ENG-123
/review-ticket ENG-123, against origin/main, with Opus and Gemini
```

Run it from the checkout that has the changes. It reports findings and changes nothing. By default, it compares against the remote default branch and uses the thread's current model.

## Credits

Parts of `review-ticket` are adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT). See its [NOTICE](skills/review-ticket/NOTICE).
