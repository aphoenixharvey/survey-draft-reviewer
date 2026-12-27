# Qualtrics export prompt

Use this after the survey is final. Paste it into the same chat as your review, fill in the last line, and send. It gives you a file to import, plus steps for the branching and carry forward, which Qualtrics' text import can't bring in.

```text
My survey is final. Prepare it for Qualtrics, using the latest version in this chat. If you can't find it, ask me to paste it and stop. Keep my wording and order.

PART 1: IMPORT FILE
Put the whole file in one code block, in Qualtrics Advanced Format. Use only these tags, each on its own line:
[[AdvancedFormat]] = first line, once
[[Block:Name]] = starts a block
[[PageBreak]] = new page
[[Question:MC:SingleAnswer]] = choose one
[[Question:MC:MultipleAnswer]] = choose all that apply
[[Question:MC:DropDown]] = dropdown
[[Question:Matrix]] = matrix, with statements under [[Choices]] and the scale under [[Answers]]
[[Question:TE:SingleLine]] or [[Question:TE:Essay]] = short or long written answer
[[Question:RO]] = rank order
[[Question:Text]] = text with no answer
[[ID:q1]] = question ID, on the line after the question tag
[[Choices]] and [[Answers]] = followed by one item per line
Rules:
- Give every question an ID in order: q1, q2, q3.
- Put any section only some people see in its own block, after the block with the question that decides it.
- If a question receives carried-forward choices, list only its own fixed choices. If it has none, use one line: DELETE ME after carry forward is set
- Never write a QSF file, and never invent tags for logic.
- Don't use repeated underscores, "open text" or "open end" in question wording.

PART 2: LOGIC SETUP LIST
Make a table: number, type, question ID or block, exact rule. Write "None" for types I don't need. Use:
- Display logic to show or hide one question.
- Branch logic to show or hide a whole block.
- Skip logic to jump ahead in a block, or to the end of the block or survey.
- Carry forward to reuse earlier answers. Name the source question and the option, such as Selected Choices or Unselected Choices. One source per question.
Use only the logic I describe below. List any other logic you'd suggest separately. Also list settings I need to add by hand, such as a text box on "Other", randomized choices (with "Other", "None of these" and "Prefer not to say" fixed at the bottom) or required answers.

PART 3: STEPS
Give me only the steps I need from this list:
1. Save the code block as a plain .txt file with UTF-8 encoding.
2. Create a new blank survey in Qualtrics.
3. Survey tab > Tools > Import/Export > Import survey. Choose the file and import it.
4. Carry forward: select the receiving question > Question behavior > Carry forward choices. Pick the source and option, then delete any DELETE ME line.
5. Display or skip logic: select the question > Question behavior.
6. Branches: Survey flow > Add a New Element Here > Branch > Add a Condition. Move the block under the branch.
7. Preview every path before sending.

Before you answer, check that every question is in the file once, every ID in the table exists in the file, and every rule depends on an earlier question.

LOGIC I WANT (who sees what, and which answers to reuse):
```
