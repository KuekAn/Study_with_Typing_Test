# Study with Typing Test

A typing test for exam study. You type model answers to exam questions, so you practise the content and the structure at the same time.

- **No backspace.** A wrong key turns the letter red and tells you what you typed. The test waits for the correct key.
- **The question shrinks.** You see the full question first. After two lines, it becomes a one-line summary. Click it to see the full question again.
- **You choose what counts.** Select **Options** to ignore capital letters, symbols, or commas and full stops, or to skip the comma in numbers such as 12,000.
- **The outline stays on the screen.** It shows every writing point, the points you finished and the point you type now. Click a point to go to it.
- **It remembers your place.** Progress and best speed stay in your browser. Nothing is sent to a server.

It is one HTML file with no build step. It works on computers and phones.

## Use it with your own subject

Open a new chat with an AI assistant. Attach your notes or past papers, and send this message:

> Read this repository, including AGENTS.md: https://github.com/KuekAn/Study_with_Typing_Test
> Adapt it to my studies. My material is attached.

The AI follows [AGENTS.md](AGENTS.md) and gives you one of these:

1. **A finished `index.html`.** Open it in a browser.
2. **A study set in JSON.** Download [`index.html`](https://github.com/KuekAn/Study_with_Typing_Test/blob/main/index.html) (use the download button on that page) and open it. Select **Questions**, then **Load your own study set**, and paste the JSON.

## Try the sample

Download `index.html` and open it in a browser. The sample has two short questions.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete app, with the sample study set inside |
| `study-set.example.json` | The same sample as a separate file, to show the format |
| `AGENTS.md` | Instructions for the AI that adapts the app |

## License

MIT. See [LICENSE](LICENSE).
