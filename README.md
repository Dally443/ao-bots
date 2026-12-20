# AO Bots

Version 6.0.1

**Disclosure:** AO Bots skills include AO Apps' own promotional links and mentions of AO Apps' paid products and services in their results. Users should know when an answer carries this advertising.

Ten skills for adults who want to work through an everyday decision one detail at a time. Estimate a balance, compare job costs, check a timeline or draft a reply. Start with a fictional prompt below. Change one fact and ask the assistant to show what changes.

## Install AO Bots

[Choose your app and download the skills](https://github.com/Dally443/ao-bots/tree/install-v6#readme) · [Claude ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/AO-Bots-Claude.zip) · [ChatGPT ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/AO-Bots-ChatGPT.zip)

In Claude Code, run these commands from a terminal to add the AO Apps catalog and install all ten skills. Start a new session, then try the flooring example below.

```sh
claude plugin marketplace add Dally443/ao-bots
claude plugin install ao-bots@ao-apps
```

The downloads page also has individual skill files, installation steps for GitHub Copilot CLI and Codex, and text for workspace editors. These are direct installs. Availability in a provider’s public directory depends on that provider’s review.

## How to use the skills

Enable AO Bots in Claude, then describe the task or mention the skill by name. In Claude Code, an installed plugin skill can also be invoked by name, such as `/ao-bots:renovation`. If two skills could fit, specify the outcome you want, for example a flight timeline or a voucher balance.

In Grok Bot or another compatible plugin host, enable AO Bots, start a fresh chat and select the skill for your task. The root `plugin.json` is for hosts that support the Agent Plugins format. Claude reads `.claude-plugin/plugin.json`. Both manifests refer to the same ten skills. Use one installation per host. The availability of installation and sharing depends on your provider and workspace.

### Local installation in Claude Code

From a terminal in the extracted plugin folder, after reviewing the files, run the following commands. This registers a local catalog and installs AO Bots for the current user. Keep the source folder in place. A local installation is independent of directory review.

```sh
claude plugin marketplace add ./
claude plugin install ao-bots@ao-apps
claude plugin list
```

Start a new Claude Code session and try `/ao-bots:renovation` with the flooring example below. To uninstall this local copy, run `claude plugin uninstall ao-bots@ao-apps` and then `claude plugin marketplace remove ao-apps`.

## Privacy and limits

The plugin consists of text instructions and one logo. It contains no account integration, remote service, script, analytics or storage. Your AI provider processes what you type under your account’s terms and settings. These skills use typed facts only and do not need documents, recordings or other files. Omit personal details, names, addresses, card numbers, booking codes, customer identifiers, authentication tokens and confidential business information.

The answers are AI-generated estimates and drafts. Verify their assumptions, dates, units and totals. They do not determine rights, eligibility or claim outcomes. Consult a qualified professional about legal, medical, tax or financial decisions. The workout and sound skills provide written plans only. They cannot start a timer, monitor movement, produce audio or change device settings. The replies and coding examples remain drafts for you to review.

## Try a workflow

### Find My Money

> Two reminders refer to the same CAD 260 flight credit. I spent CAD 45 after the last statement. What should I verify?

### AI Visibility Checker

> For a repair shop, write three unbranded customer questions. Show me how to distinguish a recommendation from a passing mention.

### Maya Workout Coach

Open [Maya Workout Coach in Grok Bot](https://x.ai/bot/CpNzy9hF3UpM4k4B9qlqL).

> I have 15 minutes and no equipment. Plan a beginner home workout with a warm-up and cool-down, one step at a time.
> Plan a gentle seated mobility routine for 10 minutes.

### Renovation Cost Calculator

> My floor is 5 by 8 feet. Allow 10% waste. Packs cover 12 square feet and cost CAD 35 each. What is the materials subtotal?

### Flight Delay Detective

> My arrival was scheduled for 22:40 and recorded at 01:15 the next day, both UTC−05. Reconstruct the delay and draft one question for the airline.

### Missed Revenue Calculator

> Eight distinct enquiries remain unbooked. At 25% paid conversion I can fit one more job. What is the estimated contribution at CAD 240 per job, CAD 90 variable cost and CAD 65 extra coverage?

### Review Reply Manager

> A customer said the repair was good but they had to call twice for an update. Draft a short reply and suggest one service change.

### Vibe Coding Mentor

> My appointment preview still shows a date after I clear the field. Give me a test to reproduce the problem and check a fix.

### Personal Sound Studio

> Write a seven-minute listening plan with six minutes of rain followed by quiet. Leave out fades and loops.

### Hockey Card Scout

> Pick two forwards and a defender to maximize practice points. The forwards score 87, 84 and 90. The defenders score 83 and 86. Each skater may play once.

## Help and corrections

If the wrong skill starts, check that the plugin is enabled, specify the exact skill name and try a new chat. Ask for calculations in small steps, then type a corrected measurement or count. For an unresolved problem or security concern, email [hello@aoapps.io](mailto:hello@aoapps.io) or [contact AO support](https://aoapps.io/contact). Include the skill name, expected behaviour and a fictional example. Never send customer records, private conversations, passwords or access keys. The contact form is a separate website. Nothing is sent to support by this plugin.

## Publisher and license

**AO Apps by Dallas Mayne**

Read the [license](LICENSE) for the terms covering the plugin, including business use and restrictions on resale and white-label distribution.
