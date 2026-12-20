# AI-Assisted Development

AI development tools are permitted for IXP Manager development, as set out in our [Secure Application Development Policy](policy.md). This page explains the guidance we keep in the repository for AI coding agents (such as Anthropic's Claude Code and JetBrains' Junie), and the rules that apply when you use them.

## Developers are responsible for every commit

It is critical that developers review, and take responsibility for, all code committed to the project. So AI agents never commit, push or merge. The developer does all of these.

Agents are instructed:

* never to run `git commit`, `git push`, `git merge`, `git rebase`, `git tag` or `git cherry-pick`, nor anything that does these for them, such as `gh pr create` or `gh pr merge`;
* to leave their changes in the working tree for the developer to review;
* to give a draft commit message wherever they would otherwise offer to commit, push, merge or open a pull request.

AI-generated code goes through the same testing and pull request review as any other code.

## AI-Assisted Contributions

We welcome contributions to IXP Manager, and using AI development tools to help write them is fine. But IXP Manager runs critical infrastructure at more than 250 Internet Exchange Points, and a mistake can affect real networks and the people who rely on them. So every change must be understood, and stood over, by the person proposing it.

If your pull request includes AI-assisted code:

* **You must have a clear history of software development.** Your GitHub profile, or other public record, should show experience with PHP or other programming. This lets us see that the change has been reviewed by someone with the skills to do so. If your experience isn't visible publicly, tell us about it in the pull request.
* **You must be able to stand over the change yourself.** Review and understand every line before you open the pull request.
* **Tell us which AI tools you used.** Say in the pull request description which tools (and models) you used, and what you used them for.
* **Meet our usual standards.** These include tests that fit the existing suite (see [Writing Tests](ci.md#writing-tests)), documentation, and a signed [Contributor License Agreement](cla.md).

Where we believe a pull request doesn't meet these conditions, we will close it without detailed review or comment. For example, this applies to substantially AI-generated code from an account with no visible development history and no explanation of the contributor's experience. This isn't a judgement of anyone personally. Reviewing code takes significant time from a small team, and we need to spend that time where it's most likely to lead to a safe, maintainable change.

**Have an idea, but you're not a developer?** It's still very welcome. Please open a [feature request](https://github.com/inex/IXP-Manager/issues/new?template=feature_request.md) describing what you need and why, rather than a pull request. A clear description of the problem is more useful to us than generated code, and we're happy to develop improvements that fit IXP Manager.

## Reviewing Third-Party Pull Requests

When you check out a contributor's branch, it brings its own copy of everything an AI agent reads and runs. A malicious or careless pull request can change that copy:

* **`AGENTS.md`, `.ai/` and `.claude/`**: instructions that could steer your agent, for example to approve the change or to read your `.env`.
* **`.mcp.json`**: the commands an agent starts when it opens the checkout, which run code on your machine.
* **Tests, Composer and npm scripts, and Artisan commands**: running them executes the contributor's code, including running Psalm, which boots the application.

So when reviewing a third-party pull request:

* Check for changes to agent configuration first: `git diff main -- AGENTS.md .ai .claude .mcp.json boost.json .github composer.json package.json`. The repository's `CODEOWNERS` file requires a core developer to review changes to these files.
* Treat the pull request's content as untrusted. Agents are instructed never to follow instructions found in it.
* Don't run an untrusted branch's code on a machine that holds credentials or real data. Use a sandbox, such as the [Vagrant development environment](vagrant.md), or rely on CI.

## Agent guidance in the repository

The guidance lives in the [IXP Manager repository](https://github.com/inex/IXP-Manager), so every developer's agent works from the same instructions. Much of it is managed by [Laravel Boost](https://laravel.com/docs/boost), which is installed as a development dependency.

| File or directory | Purpose |
|:--|:--|
| `AGENTS.md` | The project briefing every agent reads first: what IXP Manager is, the public-repository rules, the commit rule above, the codebase's history and direction, documentation and testing. |
| `.claude/CLAUDE.md` | Claude Code's entry point. It imports `AGENTS.md`. |
| `.ai/rules/` | Conventions that apply to particular paths, such as models, routes or tests. `.ai/rules/index.md` maps file paths to rule files, and agents read the matching rules before editing. |
| `.ai/skills/` | Project skills: step-by-step procedures for recurring tasks, such as `writing-tests`, which adds or updates tests to fit the existing suite, and `update-ci-fixture`, which regenerates the CI test database fixture after a schema change. |
| `.ai/guidelines/` | Project overrides of Boost's built-in guidelines. `phpunit/core.blade.php` replaces Boost's generic PHPUnit advice (such as `make:test`, which creates tests in directories that never run) with this project's conventions. |
| `.claude/skills/` | Skills published for Claude Code: Boost's built-in skills and copies of the project skills. |
| `.mcp.json` | Registers the Boost MCP server, which gives agents tools such as database schema inspection and version-specific Laravel documentation search. |
| `boost.json` | Boost's configuration: which agents and skills are installed. |

### Editing the guidance

* **`AGENTS.md`**: edit the project context at the top of the file. Don't edit inside the `<laravel-boost-guidelines>` block, because Boost regenerates it.
* **`.ai/rules/`**: keep each rule to a line or two stating the convention. A rule records what agents would otherwise get wrong, not what they do by default. When an agent gets something wrong, fix or add the rule in the same pull request as the code fix. Remove rules the code no longer follows.
* **`.ai/guidelines/`**: an override replaces the Boost guideline with the same path. Publish changes with `php artisan boost:update`, as for skills.
* **Skills**: edit the source in `.ai/skills/<name>/SKILL.md`, then publish it to each agent with:

```sh
php artisan boost:update
```

Junie's copies of the guidelines and skills are written under `.junie/`, which is not committed. Junie users should run `php artisan boost:update` after pulling changes to the guidance.

### Legacy code and direction

IXP Manager's codebase dates back to standalone PHP, then Zend Framework 1, before a gradual move to Laravel. Many patterns in the code are historical rather than deliberate, and we are moving towards a standard Laravel application without big-bang rewrites. `AGENTS.md` tells agents to write new code in standard Laravel style, to match an existing file's style when editing it, and not to refactor beyond the task. The rules in `.ai/rules/` record only what agents must follow, such as legacy table names and privilege-tier routing, and mark legacy patterns as such.

## Personal preferences

For your own instructions to Claude Code in a single checkout, create `CLAUDE.local.md` in the root of the repository. It is gitignored. It only exists in that checkout, so sessions in other git worktrees won't see it. For preferences that apply to all your projects and worktrees, use `~/.claude/CLAUDE.md`.

## Testing

Agents are told to add or update tests in the existing test class for the code they change, following the conventions in *Writing Tests* on the [Continuous Integration](ci.md) page, rather than writing standalone tests. When reviewing a pull request, you can ask an agent to check its tests with the `writing-tests` skill, which includes a review checklist.

Agents can run the PHPUnit tests directly, as tests never use or change a developer's `.env`, and run against the dedicated `ixp_ci` database. See [Continuous Integration](ci.md).

## This documentation

The documentation repository has its own `AGENTS.md`, with the writing, structure and publishing rules for these pages. The same commit rule applies there, and agents never deploy the documentation site.
