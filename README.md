# Website Screenshot Tool

View and download a remote website screenshot without opening the target page directly in the browser.

## How it works

The page sends the entered URL to Microlink, downloads the returned image, and falls back to Thum.io if the primary request fails. It normalizes input to HTTPS. The screenshot is held in browser memory for viewing and download; the theme preference is stored in local storage.

## Privacy and limitations

Microlink and, on fallback, Thum.io receive the submitted URL and fetch the target page. Only submit public URLs you are authorized to preview. Do not include credentials, private links, or access tokens. A screenshot is not proof that a page is safe.

Tailwind CSS, Lucide icons, Tone.js, and Google Fonts load from public CDNs. Provider availability, limits, and rendering are outside this project's control. Dynamic or restricted pages may not be captured completely.

## Run locally

From the repository root, start Python's built-in static server:

```powershell
python -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. Stop the server with `Ctrl+C`.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the separate [Ruger's Prompt Library](https://github.com/RugerDiv/ruger-prompt-library).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies and services retain their own licenses and terms.
