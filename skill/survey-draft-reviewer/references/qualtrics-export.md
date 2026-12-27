# Qualtrics export

Give the user two things: an **import file** and a **logic setup list**. Qualtrics' text import brings in blocks, questions, choices and scales. It has no tags for branching, display logic, skip logic or carry forward, so those are set by hand after the import.

Never write a QSF file. Qualtrics warns against editing them because they can be corrupted. Never invent a tag to stand in for logic.

## Part 1: Import file

Put the whole file in one code block, in Advanced Format. Use only these tags, each on its own line, with no spaces inside the brackets.

| Tag | Use |
|---|---|
| `[[AdvancedFormat]]` | First line of the file, once |
| `[[Block:Name]]` | Starts a block |
| `[[PageBreak]]` | Starts a new page |
| `[[Question:MC:SingleAnswer]]` | Choose one |
| `[[Question:MC:MultipleAnswer]]` | Choose all that apply |
| `[[Question:MC:DropDown]]` | Dropdown list |
| `[[Question:Matrix]]` | Matrix. Statements go under `[[Choices]]`, the scale under `[[Answers]]` |
| `[[Question:TE:SingleLine]]` or `[[Question:TE:Essay]]` | Short or long written answer |
| `[[Question:RO]]` | Rank order |
| `[[Question:Text]]` | Text with no answer, such as the introduction |
| `[[ID:q1]]` | Question ID, on the line after the question tag |
| `[[Choices]]` | Followed by one choice, or one matrix statement, per line |
| `[[Answers]]` | Followed by one matrix scale point per line |

Rules:
- Give every question an ID (q1, q2, q3) in survey order. The logic list uses the same IDs.
- Put any section that only some people see in its own block. The question that decides who sees it goes in an earlier block.
- A question that receives carried-forward choices needs only its own fixed choices, such as "None of these". If it has none, use one line: `DELETE ME after carry forward is set`. Never list the carried choices, or they will appear twice.
- Don't use two or more underscores in a row, "open text" or "open end" in question wording. Qualtrics turns those into text boxes.

## Part 2: Logic setup list

Use a table, in the order the user should work. Write "None" for any type the survey doesn't use.

| # | Type | Set it on | Rule |
|---|---|---|---|

Pick the type this way:

| Need | Use | Limits |
|---|---|---|
| Show or hide one question or choice | Display logic | Adds a page break, unless In Page is on |
| Show or hide a whole section | Branch logic on its block | Checked only after the earlier block is finished |
| Jump ahead or end early | Skip logic | Forward only, within one block, or to the end of the block or survey |
| Reuse answers from an earlier question | Carry forward | One source per question. Adds a page break. Doesn't work with In Page display logic |

For carry forward, name the exact option: Selected Choices, Unselected Choices, Displayed Choices, Not Displayed Choices, All Choices - Displayed & Hidden, or Entered Text.

Then list the settings the file can't carry, if the survey needs them: a text box on "Other", randomized choices (with "Other", "None of these" and "Prefer not to say" fixed at the bottom), and required answers.

## Part 3: Steps to give the user

1. Save the code block as a plain text file ending in `.txt`, with UTF-8 encoding. UTF-16 files fail.
2. In Qualtrics, create a new blank survey. The import adds to whichever survey is open.
3. In the **Survey** tab, go to **Tools > Import/Export > Import survey**. Choose the file and select **Import**. Refresh the page if nothing appears.
4. Set carry forward: select the receiving question, then **Question behavior > Carry forward choices**. Pick the source question and the option, then **Confirm**. For a matrix, choose **Carry forward statements** or **Carry forward scale points**. Delete any `DELETE ME` line.
5. Set display and skip logic: select the question, then **Question behavior > Display logic** or **Skip logic**.
6. Set branches: open **Survey flow**, select **Add a New Element Here > Branch**, then **Add a Condition**. Move the block so it sits under the branch.
7. Preview the survey once for every path before sending it.

Include only the steps this survey needs. Menu names can change.

## Check before you send it

- Every question in the approved survey is in the file, once, in the same order and with the same wording.
- Every ID in the logic list exists in the file.
- Every condition uses a question that comes earlier than the one it affects.
- Only tags from the table above are used.
- Every path reaches the end of the survey.

## Example

```text
[[AdvancedFormat]]

[[Block:Paying]]

[[Question:MC:MultipleAnswer]]
[[ID:q1]]
Which payment methods have you used in our online shop? Select all that apply.
[[Choices]]
Buy now, pay later
Credit or debit card
Digital wallet
Gift card
Other

[[Question:MC:SingleAnswer]]
[[ID:q2]]
Which one was the easiest to use?
[[Choices]]
DELETE ME after carry forward is set

[[Question:Matrix]]
[[ID:q3]]
How easy or difficult was each part of your last order?
[[Choices]]
Choosing a payment method
Entering my details
Finding the delivery cost
[[Answers]]
Very difficult
Difficult
Neither easy nor difficult
Easy
Very easy

[[Question:MC:SingleAnswer]]
[[ID:q4]]
Did anything almost stop you from finishing your last order?
[[Choices]]
Yes
No

[[Block:Checkout problems]]

[[Question:TE:Essay]]
[[ID:q5]]
What almost stopped you?

[[Block:About you]]

[[Question:MC:DropDown]]
[[ID:q6]]
What is your age group?
[[Choices]]
Under 18
18 to 34
35 to 54
55 or older
Prefer not to say
```

| # | Type | Set it on | Rule |
|---|---|---|---|
| 1 | Carry forward | q2 | From q1, Selected Choices. Then delete the `DELETE ME` line |
| 2 | Branch | Block "Checkout problems" | Show if q4 is Yes |
| 3 | Display or skip logic | None | |

Settings to add: a text box on "Other" in q1, and randomized choices in q1 with "Other" fixed at the bottom.

## Source

Qualtrics, import and export surveys: https://www.qualtrics.com/support/survey-platform/survey-module/survey-tools/import-and-export-surveys/
