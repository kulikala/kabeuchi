# kabeuchi

kabeuchi is an agent skill that turns a coding or chat agent into a sounding board for complex problems. It is packaged as a plugin for Claude Code and the Claude apps, and as a plain skill for other agents that read skills.

Given a complex or ambiguous request, an agent tends to answer at once from what it already knows, at the level at which you asked. The answer misses what only you know: the reasoning behind your strategy, the criteria you judge by, the method you practice but have never written down. It also stays inside your own framing of the problem. With kabeuchi, the agent works through the problem with you in order:

1. It works out what you are ultimately trying to achieve, and opens by telling you that reading and how it proposes to proceed. It proposes a higher framing of the problem itself, and keeps proposing one as the work goes on.
2. It gathers the context, looking up what it can and asking you only for what would change the work.
3. It looks for concepts and insights worth exploring and explores them with you, using first-principles thinking, second-order effects, paradox analysis or another method that fits, and it brings in ideas from outside your frame and challenges assumptions that stand in the way of a breakthrough.
4. When there is a deliverable, it agrees quality criteria with you.
5. It plans the process, then carries it out.
6. At the end, if something worth keeping surfaced, such as your criteria and ways of thinking, it offers to keep it for later work: in the agent's memory if the environment has one, otherwise as a note you can keep. It keeps only what you choose.

The agent does not stop for approval at each stage. It shows you what each stage produced so that you can correct it at any point. Where the environment can show pages, such as artifacts, the agent keeps the context it has gathered on one page: it tells you once where the page is and keeps it up to date.

The aim is a higher-order breakthrough: solving the problem at a level above the one at which it was posed, rather than working around the obstacle in front of you.

"Kabeuchi" (壁打ち) is Japanese for hitting a ball against a wall, and is used for thinking aloud with someone who returns your ideas.

## Example

An illustrative opening of a session:

> **You:** Our three-month training course for new hires gets good survey scores, but the department heads say the new hires can't do anything when they arrive. Help me redesign the course for the management meeting in January.
>
> **Agent:** Before the content, here is how I read the request. You asked me to renew the three months, but what you are after seems to be new hires who get up to speed quickly once they join a department, and who stay. If so, deciding what the course should do within the whole path from joining to working on their own will do more than rearranging the three months, and it may change the length of the course itself. The good survey scores and the heads' complaint can both be true: the course is rated by the people who took it, not by the people who receive them. Which is closer to what the meeting will judge your proposal by: how the course is rated, or how soon new hires are useful in the departments?

## When to use it

kabeuchi suits:

- requests that are complex, ambiguous or high-stakes and have to be made concrete before a reliable result can come out of them;
- work whose missing piece is your own experience, judgment, criteria or half-formed idea, rather than something the agent can look up;
- thinking something through, or bouncing ideas off someone;
- going deeper after a direct answer did not satisfy you.

It does not suit well-specified tasks with a clear answer, or questions the agent can settle by investigating on its own. The exchange takes several rounds of questions, so it is slower than a direct answer.

You do not need to name the skill: when a request fits, the agent can pick it up on its own. You can also ask for it directly, for example "let's think this through together" or "use kabeuchi".

## Supported environments

| Environment | Status |
|---|---|
| Claude Code | Yes |
| Claude apps (claude.ai on the web, desktop and mobile) | Not tested |
| Cowork | Not tested |
| Codex, Cursor, GitHub Copilot and other agents that read skills | Not tested |

The skill is a single instruction file and needs no scripts or other software. Showing the context as a page needs an environment that can show pages, such as artifacts; elsewhere the agent shows the context when you ask for it.

## Installation

Use one method only, so the skill is not installed twice. For Claude Code or another agent that reads skills, use `npx skills add`, `gh skill install` or `npx openskills install`: they install the same skill, so pick the tool you have (`npx` comes with Node.js; `gh` is the GitHub CLI). `npx skills add` and `gh skill install` install into your home folder; `npx openskills install` installs into the current repository. In Claude Code you can install kabeuchi as a plugin instead. On claude.ai and in Cowork, use [Claude apps and Cowork](#claude-apps-and-cowork).

<details>
<summary><code>npx skills add</code></summary>

Install the skill with the [`skills` CLI](https://github.com/vercel-labs/skills):

```sh
# Install
npx skills add kulikala/kabeuchi --skill '*' -g

# Update
npx skills update -g
```

`--skill '*'` installs every skill in the repository, which is kabeuchi alone. `-g` installs them in your home folder so they work in every project.

</details>

<details>
<summary><code>gh skill install</code></summary>

Install the skill with the GitHub CLI's `gh skill` command (a preview feature):

```sh
# Install
gh skill install kulikala/kabeuchi --all --scope user

# Update
gh skill update --all
```

`--all` installs every skill in the repository, which is kabeuchi alone. `--scope user` installs them in your home folder so they work in every project.

</details>

<details>
<summary><code>npx openskills install</code></summary>

Install the skill into the current repository with [OpenSkills](https://github.com/numman-ali/openskills), which also lists it in the repository's `AGENTS.md`:

```sh
# Install and list in AGENTS.md
npx openskills install kulikala/kabeuchi -y
npx openskills sync -y

# Update and list in AGENTS.md
npx openskills update
npx openskills sync -y
```

`-y` skips the prompts.

</details>

<details>
<summary>Claude Code plugin</summary>

In Claude Code, run these two commands. The first registers the kabeuchi repository as a plugin marketplace; the second installs kabeuchi from it.

```text
/plugin marketplace add kulikala/kabeuchi
/plugin install kabeuchi@kabeuchi
```

To update to the latest version, run these in a terminal and restart Claude Code:

```sh
claude plugin marketplace update kabeuchi
claude plugin update kabeuchi@kabeuchi
```

</details>

### Claude apps and Cowork

On claude.ai (web) or in the desktop app, open **Customize > Plugins**, choose **Add > Add marketplace**, enter `kulikala/kabeuchi`, and install kabeuchi. The plugin is installed on your claude.ai account, so it is also available in the mobile app and in Cowork when you sign in with the same account.

## Contributing

[`docs/agreed-constraints.md`](docs/agreed-constraints.md) lists deliberate design constraints of the skill. Keep them when changing the skill, and add new ones there.

## License

[MIT](LICENSE)
