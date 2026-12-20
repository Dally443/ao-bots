# AO Bots

**Ten skills by Dallas Mayne at AO Apps · Version 6.2.0**

Give AO Bots a few facts and ask it to check a decision. For example, a plumber gets three AI answers. One recommends the shop, another mentions it and one times out. The shop earned one recommendation in two usable answers. Ask what changes when the third answer arrives.

[Download the plugin ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/addons-v62/downloads/AO-Bots-ChatGPT.zip) · [Privacy](PRIVACY.md) · [Help](SUPPORT.md) · [License](LICENSE)

## Install the collection

The [portable plugin](https://raw.githubusercontent.com/Dally443/ao-bots/addons-v62/downloads/AO-Bots-ChatGPT.zip) contains ten skills. Choose the method your host supports. These are direct installation options. Public catalog availability and workspace permissions vary. If you already have AO Bots enabled, check the version before installing another copy.

### ChatGPT on the web

Download the ZIP and leave it compressed. Open [Plugins](https://chatgpt.com/plugins), choose **Add ZIP file** if offered, and select the download. Review the imported skills, enable the plugin and start a new chat. [ChatGPT plugin help](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)

### Codex CLI

Use a version with the plugin commands. Review the source first. These commands register the AO Apps catalog from this branch, install the plugin and list available plugins.

```sh
codex plugin marketplace add Dally443/ao-bots --ref addons-v62
codex plugin add ao-bots@ao-apps
codex plugin list
```

Start a new session. Ask for the **Renovation Cost Calculator** using the flooring example below. For a local checkout of this branch, run `codex plugin marketplace add ./` from the repository root in place of the first command. Keep that folder in place. [Codex plugin guide](https://developers.openai.com/plugins/build/plugins)

### Cursor and Grok Build

Extract the ZIP into a new folder called `ao-bots`. Put that folder in `~/.cursor/plugins/local/` for the editor. Check that `~/.cursor/plugins/local/ao-bots/plugin.json` sits alongside the `skills` directory and reload the editor. For the Grok Build terminal UI, use `~/.grok/plugins/ao-bots/`. Local imports depend on workspace settings. [Plugin installation reference](https://cursor.com/docs/plugins)

### GitHub Copilot in VS Code

Extract the ZIP. Copy the individual folders inside `skills/` into `.github/skills/` in a private project, preserving any existing files. Keep the license with the copy. Start a fresh agent session. [Supported skill locations](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)

### Gemini Apps

Extract the ZIP. On the Gemini Skills page, choose **Create → Upload** and select one skill’s `SKILL.md` at a time. Review the instructions and save. [Gemini skill import guide](https://support.google.com/gemini/answer/18977944)

## Try the skills

Use fictional or redacted examples. These expected outcomes are checks you can run after installation. Change one fact and ask what changed.

| Skill | Prompt | What to look for |
| --- | --- | --- |
| [AI Visibility Checker](skills/ai-visibility/SKILL.md) | A Calgary plumber was recommended once, mentioned once and one query timed out. How should I score that? | One of two usable answers recommended the shop. Retry the timeout. |
| [Review Reply Manager](skills/reviews/SKILL.md) | A customer liked the repair but called twice for an update. Draft a reply and one dispatch improvement. | An editable public reply and a measurable change for the next shift. |
| [Missed Revenue Calculator](skills/missed-calls/SKILL.md) | Twelve distinct unbooked leads have a 25% paid conversion rate. I have two spare slots at CAD 250 each. Estimate sales. | Three expected jobs before capacity, capped at two jobs and CAD 500. |
| [Renovation Cost Calculator](skills/renovation/SKILL.md) | My floor is 5 by 8 feet. Allow 10% waste. Packs cover 12 square feet and cost CAD 35 each. What should I order? | Four packs cost CAD 140. Increase the length to 9 feet and it becomes five packs. |
| [Find My Money](skills/find-my-money/SKILL.md) | Two reminders refer to the same CAD 260 travel credit. I spent CAD 45 after the last statement. What should I check? | An estimated CAD 215 balance if the original credit was unused and partial use is allowed. |
| [Flight Delay Detective](skills/flight-delay/SKILL.md) | Arrival was due Friday at 22:00 and logged Saturday at 01:45 in the same time zone and offset. What was the delay? | Three hours and 45 minutes, without inferring eligibility for compensation. |
| [Maya Workout Coach](skills/maya/SKILL.md) | I have three minutes for intervals after warm-up. How many 30-second rounds with 15 seconds between rounds fit? | At most four rounds in 165 seconds. Rest longer if needed. |
| [Personal Sound Studio](skills/sound-studio/SKILL.md) | Write a seven-minute listening plan with six minutes of rain followed by quiet. Leave out fades and loops. | Six minutes of rain and a minute of silence in a written plan. |
| [Vibe Coding Mentor](skills/vibe-coding/SKILL.md) | My appointment preview keeps the old date after I clear the field. Give me a test to reproduce and check the fix. | Steps to expose the stale date and verify recovery after a valid date is entered. |
| [Hockey Card Scout](skills/hockey-scout/SKILL.md) | Pick two forwards and a defender for the highest total score. Forwards score 87, 84 and 90. Defenders score 83 and 86. Each can play once. | 90 + 87 + 86 gives 263 practice points. |

## Scope and limits

Use anonymous text. AI Visibility Checker and Review Reply Manager can use public web search only when requested and supported by the host. No AO account, API key or payment is needed. The plugin cannot access private accounts, post responses, send messages, monitor a business or operate devices.

Check dates, arithmetic and assumptions before relying on a result. Consult a qualified professional for individualized legal, financial or medical decisions. The workout and listening skills produce written plans. They cannot monitor movement, play sound or run a timer.

[Get support](SUPPORT.md) · [Contact AO Apps](mailto:hello@aoapps.io)
