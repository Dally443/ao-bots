# AO Bots • Install ten skills

**AO Apps by Dallas Mayne** · Version 6.0.0 · [Browse the source](https://github.com/Dally443/ao-bots/tree/a7340e731f399b9e6ac3dec79f936e239f18a8cc) · [License](LICENSE) · [File checksums](downloads/SHA256SUMS)

Try one small task. Give Renovation Cost Calculator a 5 by 8 foot floor, 10% waste and 12 square feet per pack. It should suggest four packs. Change the length to 9 feet and check that the answer becomes five.

These downloads contain written instructions for your AI app. They work from text you provide. They do not connect to accounts, send messages, post replies, monitor movement or collect usage data for AO. Use fictional examples and check results. Your provider processes your chat under its own terms. Review the [license](LICENSE) before use. The host may charge for access or usage.

[Try AI Visibility Checker and Review Reply Manager](https://bots.aoapps.io/) · [Download just the two business skills](https://github.com/Dally443/ao-bots/tree/business-install#readme)

## Get all ten

Choose one option for your app. All ZIP files linked here are complete downloads. Import the file without unpacking it unless the instructions say otherwise. Access depends on your plan and workspace. These are direct installs. A public store listing and approval are separate.

| App | File and installation |
|---|---|
| Claude | [Claude ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/AO-Bots-Claude.zip) · In [Claude](https://claude.ai/), use the plugin upload option if offered. Individual skills are below. |
| ChatGPT | [ChatGPT ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/AO-Bots-ChatGPT.zip) · In [Plugins on the web](https://chatgpt.com/plugins), use **Add ZIP file** where available. |
| Perplexity Computer | [Perplexity ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/AO-Bots-Perplexity.zip) · In [Plugins](https://www.perplexity.ai/plugins), use **Add custom** and upload. You can also import the [public repository](https://github.com/Dally443/ao-bots). |
| Cursor | [Skill folders](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/AO-Bots-Cursor.zip) · Extract into a temporary folder and copy the ten folders inside skills into your project's `.cursor/skills/`. Keep any existing folders of the same name separate. |

## Install one at a time

In Gemini on the web, go to Skills and choose Upload. In Claude, use the option to upload a skill or plugin. For Mistral Vibe Work choose Context → Skills → New Skill. For Microsoft 365 Copilot use an eligible Agent Builder workspace. The last column supplies a name, description and instructions to copy into the editor. Keep any added tools, actions or knowledge sources off to try the text alone.

| Skill | Gemini | Claude | Mistral or Microsoft 365 |
|---|---|---|---|
| Find My Money | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/find-my-money.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/find-my-money.zip) | [Copy text](editors/find-my-money.txt) |
| AI Visibility Checker | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/ai-visibility.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/ai-visibility.zip) | [Copy text](editors/ai-visibility.txt) |
| Maya Workout Coach · [Grok Bot](https://x.ai/bot/CpNzy9hF3UpM4k4B9qlqL) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/maya.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/maya.zip) | [Copy text](editors/maya.txt) |
| Renovation Cost Calculator | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/renovation.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/renovation.zip) | [Copy text](editors/renovation.txt) |
| Flight Delay Detective | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/flight-delay.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/flight-delay.zip) | [Copy text](editors/flight-delay.txt) |
| Missed Revenue Calculator | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/missed-calls.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/missed-calls.zip) | [Copy text](editors/missed-calls.txt) |
| Review Reply Manager | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/reviews.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/reviews.zip) | [Copy text](editors/reviews.txt) |
| Vibe Coding Mentor | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/vibe-coding.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/vibe-coding.zip) | [Copy text](editors/vibe-coding.txt) |
| Personal Sound Studio | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/sound-studio.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/sound-studio.zip) | [Copy text](editors/sound-studio.txt) |
| Hockey Card Scout | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/gemini/hockey-scout.zip) | [ZIP](https://raw.githubusercontent.com/Dally443/ao-bots/install-v6/downloads/claude/hockey-scout.zip) | [Copy text](editors/hockey-scout.txt) |

## Install from a terminal

Run only the pair for your chosen app. These commands register the AO Apps catalog and install AO Bots. Start a new session after installation.

### Claude Code

```sh
claude plugin marketplace add Dally443/ao-bots
claude plugin install ao-bots@ao-apps
```

### GitHub Copilot CLI

```sh
copilot plugin marketplace add Dally443/ao-bots
copilot plugin install ao-bots@ao-apps
```

### Codex CLI

```sh
codex plugin marketplace add Dally443/ao-bots --ref install-v6
codex plugin add ao-bots@ao-apps
```

## Help

If you do not see a skill, check workspace permissions and look under installed plugins. If a detail changes, enter the correction in the same conversation. Direct upload copies may need to be replaced manually when a new version is available.

For help, email [hello@aoapps.io](mailto:hello@aoapps.io) with the app, version and a fictional example. Leave out account information and private chats.
