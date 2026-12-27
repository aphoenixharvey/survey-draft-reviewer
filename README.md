<p align="center">
  <img src="assets/social-preview.png" width="100%" alt="12 Days of Christmas for Marketers Who Build, day 2: Survey draft reviewer. A cream ornament with the number 2 hangs from a coral paper-ring garland, with snowflakes on soft navy and the Phoenix Harvey wordmark.">
</p>

# Survey draft reviewer

<sub>12 Days of Christmas for Marketers Who Build · Day 2 · December 27, 2026</sub>

## What it does

Get suggestions for how to improve survey questions and design for more accurate results.

The survey draft reviewer is a skill for an AI assistant that reviews survey drafts, optimizes their design, and checks them against best practices. It gives actionable feedback on clarity, structure and bias before you send the survey.

You get two parts back:

- **Quick Summary:** critical issues and top fixes.
- **Detailed Fixes:** specific question-by-question feedback with the reason behind each fix, before/after examples, questions to consolidate, and a better order.

No draft yet? List the things you want to know. It writes a first draft that follows the same rules, and tells you what to save for another survey.

When the survey is final, it can also prepare it for Qualtrics: a file to import, plus a setup list for branching, display logic, skip logic and carry forward.

It reviews the questions, not the answers. It doesn't analyze survey responses.

## Who it's for

Marketers attempting to improve survey design to reduce bias and get more accurate answers to the most pressing questions

## Demo

Upload your survey questions or things you want to know and the reviewer makes suggestions for how to improve the survey according to survey best practices that avoid introducing bias and reduce survey fatigue.

Try it with [the sample survey](demo/sample-survey.md), which has mistakes added on purpose. The company in it is invented.

## Setup

Pick one. Options 1 and 2 work with free accounts, though free plans limit how much you can use them each day. Option 3 needs a plan that includes Perplexity Computer.

### Option 1: Copy and paste (any AI chatbot)

**You need:** ChatGPT, Claude, Gemini, Copilot or a similar chatbot. There is nothing to install or upload.

1. Open [the prompt](prompt/copy-paste-prompt.md) and copy everything in the box.
2. Paste it into a new chat.
3. Fill in the three lines at the bottom: your objective, your audience, and your survey draft or the things you want to know.
4. Send it. For a draft, you should see a Quick Summary, then Detailed Fixes. For a list, you should see a new survey draft.

To reuse it, save the prompt as the instructions for a project, or for any custom assistant your chatbot offers. Leave off the last three lines and paste those into each new chat.

### Option 2: Install the skill (Claude)

**You need:** a Claude account. Free works. Code execution must be on in **Settings > Capabilities**.

1. Download [survey-draft-reviewer.zip](survey-draft-reviewer.zip). Don't unzip it.
2. In Claude, open **Plugins**, then **Add**, then **Upload plugin**, and choose the ZIP. If your sidebar shows **Customize** instead, go to **Customize > Skills > + > Create skill > Upload a skill**.
3. Check that the skill is switched on in your skills list.
4. Start a chat, paste your survey, and ask: "Review this survey draft." To start from scratch, ask: "Write a survey that tells me..." and list what you want to know.

Menu names change. If yours look different, see [Claude's guide to skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Option 3: Install the skill (Perplexity)

**You need:** a Perplexity plan that includes Computer. On a free account, use Option 1.

1. Download [survey-draft-reviewer-perplexity.zip](survey-draft-reviewer-perplexity.zip). Don't unzip it. It holds the same skill, packed the way Perplexity needs it.
2. In Perplexity Computer, open the **Plugins** page. Select **Add custom**, then **Upload plugin or skill**, and choose the ZIP.
3. Check that it shows on the **Installed** tab.
4. Start a task, paste your survey, and ask: "Review this survey draft."

If yours looks different, see [Perplexity's guide to skills](https://www.perplexity.ai/help-center/en/articles/13914413-how-to-use-computer-skills).

### Other tools

Using Claude Code or another tool that reads `SKILL.md` files? Copy the `skill/survey-draft-reviewer` folder into its skills folder.

### Send the final survey to Qualtrics

1. In the same chat, say: "This is final. Export it for Qualtrics." If you used copy and paste, send [the Qualtrics prompt](prompt/qualtrics-export-prompt.md) instead.
2. Say who should see which questions, and which answers to carry forward.
3. Save the code block you get as a `.txt` file. In Qualtrics, import it from **Survey > Tools > Import/Export > Import survey**.
4. Follow the setup list to add the logic. Qualtrics' text import brings in questions, not logic, so this part is by hand.
5. Preview every path before you send the survey.

To see what an import file looks like, open [the sample](demo/sample-qualtrics-import.txt).

### Check it yourself, no AI needed

Use the [survey review checklist](checklist/survey-review-checklist.pdf) (PDF, one page). Print it, or check the boxes on screen. It covers the same points the skill does, so you can use it on its own or as a last look before you send.

For the reasons behind each check, read the [survey design best practices guide](guide/survey-design-guide.pdf) (PDF, four pages).

### Before you paste

Leave out names, customer data and anything confidential. Free AI plans may use your chats to improve their models, so check your settings.

## How to adapt it

To adapt the survey draft reviewer, edit its numbered rules. The skill and the prompts are plain text, so you can change them in any text editor without writing code.

- **Match your survey type:** add a rule for the surveys you send most, such as customer satisfaction, event feedback, brand awareness or win-loss surveys. For example: "Event surveys take under three minutes."
- **Match your team's standards:** change the 25-word limit, the 5-point scale or the number of matrix items. Add words your brand always or never uses.
- **Match your audience:** add what the reviewer should know about the people who take your surveys, such as their reading level, language or industry terms.
- **Match your survey tool:** the export step is written for Qualtrics. For another tool, such as SurveyMonkey or Google Forms, replace the [Qualtrics export guide](skill/survey-draft-reviewer/references/qualtrics-export.md) with that tool's import rules.
- **Change the reasons behind the rules:** edit the [survey design guide](skill/survey-draft-reviewer/references/survey-design-guide.md), which also lists its sources.

**Where to make the change**

| If you use | Edit | Then |
|---|---|---|
| Copy and paste | [The review prompt](prompt/copy-paste-prompt.md) | Paste the new version into a new chat |
| The Claude skill | [SKILL.md](skill/survey-draft-reviewer/SKILL.md) | Zip the `survey-draft-reviewer` folder again and upload it |
| The Perplexity skill | [SKILL.md](skill/survey-draft-reviewer/SKILL.md) | Zip `SKILL.md`, `LICENSE.txt` and the `references` folder together, without the outer folder, and upload it |

Test each change on [the sample survey](demo/sample-survey.md) before you use it on your own.

## License

Code: [MIT](LICENSE). The skill, guides, prompts and other docs: [CC BY 4.0](LICENSE-docs), so you may reuse and adapt them, including for paid work, as long as you credit Phoenix Harvey. This includes the skill ZIPs, the checklist and the PDF guide, but not the Phoenix Harvey name, wordmark or typewriter key.

---

<sub>Part of the [12 Days of Christmas](https://github.com/aphoenixharvey) series by Phoenix Harvey.</sub>
