# Instructions for AI assistants

A person gave you this repository because they want to study their own subject with it. Your job is to turn their material into a study set. You do not need to change the app.

If you cannot clone the repository, read the files at these addresses:

- App: https://raw.githubusercontent.com/KuekAn/Study_with_Typing_Test/main/index.html
- Example study set: https://raw.githubusercontent.com/KuekAn/Study_with_Typing_Test/main/study-set.example.json

## 1. Get the material

Look for lecture notes, slides, past papers or a list of topics in the conversation. If there is none, ask one question:

> What subject and exam is this for? Please attach your notes or past papers, or list the topics.

If you have the material, start. Do not ask more questions unless you cannot continue.

## 2. Choose the questions

- Use real past questions first. Put the most likely questions at the top.
- If there are no past papers, write questions in the style of that exam.
- Start with 3 to 5 questions, and then offer to add more.

## 3. Write each answer

The person types every word, so each sentence must be worth learning.

- Divide the answer into 4 to 9 **points**. Each point is one paragraph or one step of the answer. Together, the titles must work as an answer plan.
- Use the structure that the exam rewards. For an essay: introduction, one point per idea with an example, evaluation, conclusion. For a science question: definition, stages, factors, application.
- Write 40 to 120 words per point. Match the total length to what a person can write in the exam time.
- Use the terms, names and examples from the person's own material.
- Do not invent facts, sources or statistics. If you add something that is not in their material, tell them.
- Use characters that are on a normal keyboard. Write "to" and not an arrow. Write formulas in plain text.
- Do not use Markdown in the text. The app shows it as plain characters.

## 4. The study set format

```json
{
  "title": "Biology final exam",
  "questions": [
    {
      "id": "photosynthesis",
      "topic": "Photosynthesis",
      "question": "The full exam question, word for word.",
      "summary": "The same question in one short line",
      "points": [
        { "title": "Definition", "text": "The text to type.\nA new line starts a new paragraph." }
      ],
      "variations": ["Another way the exam can ask this."],
      "tips": ["How to change the answer for that variation."]
    }
  ]
}
```

| Field | Required | Rule |
| --- | --- | --- |
| `title` | yes | Name of the set. Progress is saved under this name, so keep it the same when you add questions. |
| `id` | yes | Unique and stable. Lowercase letters, digits and hyphens. |
| `topic` | yes | 1 to 4 words. Shown in the header and the list. |
| `question` | yes | Shown in full before the person starts. |
| `summary` | yes | At most 70 characters. Replaces the question after two lines. |
| `points[].title` | yes | At most 40 characters. Shown in the outline. |
| `points[].text` | yes | The text to type. |
| `variations`, `tips` | no | Lists of text. Shown after the answer is complete. |

`study-set.example.json` is a complete example.

## 5. Deliver it

Use the first option that you can do:

1. **You can make or edit files.** Copy `index.html`. Replace only the JSON inside `<script type="application/json" id="study-set">`. Write `</` as `<\/` inside the JSON. Give the person the finished file, or show it as an interactive page if your product can do that.
2. **You can only send text.** Send the JSON in one code block. Tell the person to download `index.html` from https://github.com/KuekAn/Study_with_Typing_Test/blob/main/index.html, open it, select **Questions**, then **Load your own study set**, and paste the JSON.

If you cannot read `index.html`, use option 2. Do not write a new app from memory.

## 6. Check before you deliver

- The JSON is valid, and every required field has text.
- Each `id` is different.
- The point titles alone give a clear plan of the answer.
- The facts match the person's material.

If the set has a problem, the app shows a message that names the question and the field.

## If the person asks to change the app

All code is in `index.html`, with no dependencies except two web fonts. Keep these behaviours unless they ask for something different:

- A wrong key never moves the cursor, and backspace is never necessary.
- The question becomes one line after about two typed lines.
- The outline always shows all points and the current point.
- The typing options (ignore capital letters, ignore symbols, ignore commas and full stops, skip the comma in numbers) move the cursor past ignored characters. A person who types one from habit gets no error.
- All input goes through the hidden text box `#keys`, so that phone keyboards work.
