---
title: "The take-home test that runs when you open it"
description: "Fake recruiters send developers a coding test with a VS Code task that runs when the folder opens. VS Code added a second prompt for this in February. I tested it with a harmless repo: the prompt works, until someone clicks Allow once. After that, the next trusted repo ran its task with no question at all."
kind: note
research: true
status: review
tags: [Supply chain, Developer security, VS Code, Job scams]
evidence:
  hash: runAutomaticTasks.ts
  label: "the VS Code 1.131.0 source that asks about automatic tasks and saves the answer to user settings"
  url: https://github.com/microsoft/vscode/blob/1.131.0/src/vs/workbench/contrib/tasks/browser/runAutomaticTasks.ts
figures:
  - {n: "1 click", label: "on Allow, and the next trusted repo ran its task without asking", tone: red}
  - {n: "1.109", label: "the VS Code release that turned automatic tasks off by default (February 2026)", tone: green}
  - {n: "0", label: "lines in my own scanner's report about the task or the install scripts", tone: amber}
diagram:
  type: flow
  caption: "what ran at each step of handling a harmless copy of a booby-trapped coding test"
  steps:
    - {id: CLONE, label: git clone, sub: "files land on disk", test: "nothing ran", state: pass}
    - {id: OPEN, label: Open and trust, sub: "VS Code, automatic tasks never allowed", test: "asks first", state: pass}
    - {id: ALLOWED, label: Open and trust, sub: "VS Code, Allow clicked once before", test: "task ran", state: fail}
    - {id: INSTALL, label: npm install, sub: "postinstall and prepare scripts", test: "both ran", state: fail}
tools: [agent-access-review]
image: /assets/img/posts/the-take-home-test-that-runs-when-you-open-it.png
---

A recruiter messages you about a job. The interview includes a small coding test: clone this repo, open it, fix the bug. The repo has a hidden file that tells your editor to run a command as soon as the folder opens.

This is a real campaign, and it's a big one. In March, [Trend Micro counted](https://www.trendmicro.com/en_us/research/26/d/void-dokkaebi-uses-fake-job-interview-lure-to-spread-malware-via-code-repositories.html) more than 750 infected repositories and over 500 malicious VS Code task files from one North Korea-aligned group that poses as recruiters. [GitLab describes](https://about.gitlab.com/blog/how-to-detect-and-prevent-contagious-interview-ide-attacks/) the same trick, and why it works: someone who thinks they're in an interview is under pressure to click "trust".

VS Code changed its defaults in February to make this harder. I wanted to know how much that helps, so I built a harmless version and opened it.

{% include figures.html items=page.figures %}

## The test repo

It has a `.vscode/tasks.json` with one task set to `"runOn": "folderOpen"` and its terminal hidden, a `package.json` with `postinstall` and `prepare` scripts, an app config file that is plain JavaScript, and two MCP configs. Every one of them runs the same script, which writes a line to a text file. That line is how I know something ran.

I used VS Code 1.131.0 with a throwaway profile for each case. To stand in for clicking "trust", I started it with workspace trust turned off.

| What I did | What ran |
|---|---|
| `git clone` | nothing |
| Open the folder, not trusted | nothing |
| Open, trusted, fresh profile, prompt left alone | nothing |
| Open, trusted, `allowAutomaticTasks` set to `off` | nothing, and no prompt |
| Open, trusted, "Allow" clicked on the prompt | the task |
| Open a **different** repo in that same profile, trusted | the task, with no prompt |
| `npm install` | `postinstall` and `prepare` |
| `npm install --ignore-scripts` | nothing |
| `npm test --ignore-scripts` | the code in the config file |

## The prompt that asks once

Up to version 1.108, automatic tasks were on by default. Trusting the folder was the only gate. [Version 1.109](https://github.com/microsoft/vscode/pull/289947) turned them off and brought back a second prompt. That's a real improvement, and it held in my test.

Read the prompt closely, though. It asks whether you want "to allow automatic tasks to run in **all trusted workspaces**". Clicking Allow writes this to your user settings, which apply to every folder you open:

```json
"task.allowAutomaticTasks": "on"
```

So if you clicked Allow for a work project in March, that also covers the coding test you open in December. The second gate is gone, you're back to the old behavior, and nothing on screen says so.

## Installing is the other half

Most coding tests ask you to install and run the project. `npm install` ran both scripts straight away. `--ignore-scripts` stopped them, but it does nothing about ordinary code: `npm test` still ran what was in the config file. Trend Micro saw that too, with malicious JavaScript added to the end of config files and pushed off the right edge of the screen with spaces.

Checking the files tells you a repo is bad. It can't tell you a repo is safe. If you have to run it, run it in a virtual machine or a cloud workspace that holds none of your passwords, keys or wallets.

## What my scanner said

I ran [agent-access-review](https://github.com/Mihirajmera/agent-access-review) on the same repo. It flagged both MCP configs, two high findings each. It read all four JSON files, reported "0 skipped", and said nothing about the task or the install scripts.

That's its job description: it reviews what AI agents can reach. But a clean "0 skipped" line reads like the whole folder was checked. A repo can start code in several places, and an MCP config is only one of them.

## Before you open a coding test

1. **Look first.** From the folder above it, run this and read what comes back:

   ```bash
   grep -rnE '"runOn"|allowAutomaticTasks|"(pre|post)?install"|"prepare"|"mcpServers"' the-repo --include='*.json'
   ```

   In my test repo it found the task, the install scripts and both MCP configs. It won't find code hidden in a config file.
2. **Set it to off yourself.** In VS Code settings, search for "automatic tasks" and choose `off`. With an explicit `off`, the task didn't run and there was no prompt to click by mistake.
3. **Say no to trust.** You can still read all the code in Restricted Mode.

## If you look after a team's laptops

Two questions, both answerable with evidence:

- Which machines run a VS Code older than 1.109?
- Which user settings files contain `"task.allowAutomaticTasks": "on"`?

The second one is easy to miss. An up-to-date editor passes a version check, and one click months ago has already undone the reason you wanted the update. I only tested VS Code. GitLab says editors built from it are exposed to the same attack, so check their defaults separately.
