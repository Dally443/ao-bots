# AO Local Business

**AI Visibility Checker** and **Review Reply Manager** by AO Apps by Dallas Mayne

Use the two skills together to see what a prospective customer might hear about a local business and how the owner could respond to a review. The skills work from anonymous examples you type. They do not access review accounts, search the internet, confirm rankings, publish replies or request reviews.

## Install

[Choose your platform](https://github.com/Dally443/ao-bots/tree/business-install#readme) for direct downloads and setup instructions. If using Perplexity Computer, choose Plugins → Add custom and import this exact GitHub branch or use the ZIP. Check that the preview lists two skills. For Claude, upload the Claude plugin ZIP from the downloads page. Only install one copy if your existing AO Bots package already includes these two skills.

To install in Claude Code, download and unpack the Claude ZIP, enter the unpacked folder in a terminal, then run the following commands.

```sh
claude plugin marketplace add ./
claude plugin install ao-local-business@ao-local
```

Keep that directory in place. Start a new chat and select the relevant skill. To remove this local install, run `claude plugin uninstall ao-local-business@ao-local` and then `claude plugin marketplace remove ao-local`.

## Try the skills

1. **Plan a fair test.** “Give me three questions a customer in Calgary might ask about finding a plumber. Keep the company name out.” Use the questions in fresh conversations under consistent settings.
2. **Score actual answers.** “I have one verified recommendation, a duplicate copy of it, a mention without endorsement and one timeout. How many answers recommended us?” Expect one recommendation out of two usable answers. Change the mention to a confirmed recommendation and ask for an update.
3. **Draft a reply.** “A customer said the repair was solid but they had no update about pickup. We can take calls at the shop. Write a short reply and one change for tomorrow.” Review the draft and verify the details yourself.
4. **Find a pattern.** “Three distinct reviews for one week. Two mention delays and one praises the staff. Each has text. How can we measure a fix?” Expect the sample size and a measurable experiment.

## Privacy and troubleshooting

Use fictional or anonymized facts. Omit customer names, addresses, phone numbers, records and account details. This plugin contains instructions and a logo. It has no scripts, developer server, account connections, analytics or storage. Your AI provider processes conversations under its own terms. Check drafts, assumptions and results before relying on them. A small sample cannot establish how often all customers see your business.

If a skill is missing, check your workspace permissions, confirm installation and open a fresh conversation. If a host cannot import a branch, use the direct ZIP for your app. For help, email [hello@aoapps.io](mailto:hello@aoapps.io) with your app, version and a fictional example.

[Usage license](LICENSE) · [Support](https://aoapps.io/contact)
