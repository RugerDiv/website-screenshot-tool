# Website Screenshot Tool

View and download a remote website screenshot without opening the target page directly in the browser.

![Quick start: clone or download the project, run a local server, open it in a browser, and pull updates](docs/images/quick-start.svg)

## How it works

The page sends the entered URL to Microlink, downloads the returned image, and falls back to Thum.io if the primary request fails. It normalizes input to HTTPS. The screenshot is held in browser memory for viewing and download; the theme preference is stored in local storage.

## Privacy and limitations

Microlink and, on fallback, Thum.io receive the submitted URL and fetch the target page. Only submit public URLs you are authorized to preview. Do not include credentials, private links, or access tokens. A screenshot is not proof that a page is safe.

Tailwind CSS, Lucide icons, Tone.js, and Google Fonts load from public CDNs. Provider availability, limits, and rendering are outside this project's control. Dynamic or restricted pages may not be captured completely.

## Clone, run, and update

This is a static browser app: no package installation or build step is required. Install Git and Python 3 to clone and serve it locally.

On Windows, open PowerShell or the VS Code integrated terminal:

```powershell
git clone https://github.com/RugerDiv/website-screenshot-tool.git
cd website-screenshot-tool
py -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. In VS Code, use **File > Open Folder** to open `website-screenshot-tool`, then **Terminal > New Terminal** to run the command. If `py` is not recognized, use `python -m http.server 8000`. Stop the server with `Ctrl+C`.

On Android with Termux, run:

```sh
pkg update
pkg install git python
git clone https://github.com/RugerDiv/website-screenshot-tool.git
cd website-screenshot-tool
python -m http.server 8000
```

Open <http://127.0.0.1:8000> in the phone's browser. Stop the server with `Ctrl+C`.

To update a clone, run `git pull origin main` from inside `website-screenshot-tool`. A ZIP download is not a Git clone; download and extract the latest ZIP to update it.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies and services retain their own licenses and terms.
