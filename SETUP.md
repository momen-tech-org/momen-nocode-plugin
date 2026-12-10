# Connect to Momen

If a user gave you this file, they want you to connect yourself to their Momen account so you can build and change Momen apps for them. Do every step yourself. Ask the user only where a step says so. After each step, tell the user in one line what you did and what comes next.

If you have done this before, run `npx -y momen-mcp@2.9.1 whoami` first. If it shows the account, skip to step 5.

## 1. Make sure the tool runs

You need a computer where you can run shell commands, with Node.js 18 or later. Install Node.js if it is missing. Then check:

    npx -y momen-mcp@2.9.1 --help

## 2. Connect the tool

- If you can add MCP servers, add one named "Momen" that runs: `npx -y momen-mcp@2.9.1 mcp`
- Otherwise, use it as a command-line tool and register it in whatever form your platform uses for tools. `npx -y momen-mcp@2.9.1 --help` lists the commands; each takes its arguments as JSON: `npx -y momen-mcp@2.9.1 <command> --args '<JSON>'`

## 3. Log in

    npx -y momen-mcp@2.9.1 login --device

It prints a link right away, with the code already at the end of it, and the code on its own. Send the user the complete link exactly as printed, written out as plain text: the whole URL, including the code after `#code=`. Do not hide it behind link text, shorten it, or send the address without the code instead. Also send the code, and ask them to open the link on their phone or computer, sign in to Momen, check that the page shows the same code, and click "Approve and connect". Then, without waiting for their reply, run:

    npx -y momen-mcp@2.9.1 login --device --wait

Each run waits up to about a minute. While it reports the login is still pending, run it again, until it succeeds or the code expires. If the code expired, start again from `login --device`. If the user cannot see your messages until you finish replying, stop after sending the link instead, and run `--wait` once they say they are done. Never ask for the user's password.

## 4. Learn how to use Momen

Read the skills in https://github.com/momen-tech-org/momen-nocode-plugin under plugin/skills/, starting with momen-platform/SKILL.md. Save them, together with what you set up in steps 2 and 3, as a reusable skill.

## 5. Try it

    npx -y momen-mcp@2.9.1 projects search

Tell the user which account you are connected to and list their projects.

## Rules

- This login can change every project in the account. Ask the user before any change, deployment or deletion.
- Never print, log or share the credential.
