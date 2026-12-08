# Antimatter - Developer docs
Welcome ! Here is everything you need to know about Antimatter in order to contribute/learn about.
## Structure
Before diving into the source code, let's see how the project is structured and what each file does:
### Folders

- `src/` Source code
- `src/locales` Translations for the app (in `.json`)
- `src/assets` 2 `.svg` files for the preferences menu
- `build_cmds/` Build templates
- `Flatpak/` Metainfo, manifest and everything related to distributing to flathub
- `flatpak-tools/` Contains a python script to generate dependencies for the manifest
- `Screenshots/` Contains screenshots of the app when it was in 1.7 alpha (didn't change much to this day)
- `dependencies/` Contains dependencies, split depending on platforms and editions (Full/Flathub, Windows/Linux)
### Files

#### At root
- `index.html` Full project website
- `google19ffdb16d91c6d16.hmtl` Some random file to be indexed into google
- `wrapper` Launcher for Antimatter (Flatpak)
- `LICENSE.md` License (MIT)
- `README.md` Project presentation on github
- `CODE_OF_CONDUCT.md` Code of Conduct

#### At `src/`
- `main.py` Main entry file and UI shell, also handles file opening/saving and etc..
- `about.txt` Contains credits and github usernames of contributors
- `discord.py` Contains main Discord RPC methods
- `git.py` Git actions (clone, commit, stage, pull & push) module, it handles the dashboard and the main git functions
- `i18n.py` Parses the translations from the `.json` files in `src/locales` and applies them into the UI depending on selected language
- `issues.py` Main dashboard for the "Find issues" dashboard, powered by `Ruff`
- `lsp.py` Module for showing completions and suggestions when editing code
- `codeview.py` Full custom code viewer and syntax highlighter. It targets speed, simplicity and snappiness over everything else.
- `settings.py` The module that applies your choices in `preferences.py`
- `preferences.py` UI wrapper for `settings.py`
- `util.py` Basic utilities (like .venv environments creation and about Antimatter menu)
- `task.py` Module for running and compiling scripts
- `terminal.py` Live PTY terminal module

#### At `src/locales/`
- `de.json` German translation
- `fr.json` French translation
- `en.json` English translation
- `it.json` Italian translation
- `nl.json` Dutch translation
- `pl.json` Polish translation
- `tr.json` Turkish translation
- `pt.json` Portuguese translation
- `es.json` Spanish translation

#### At `Flatpak/`
- `io.github.comicalsoftwares.antimatter.json` Manifest
- `io.github.comicalsoftwares.antimatter.metainfo.xml` Flathub Store listing
- `io.github.comicalsoftwares.antimatter.desktop` Desktop launcher
- `python3-deps.json` Dependencies for manifest

#### At `flatpak-tools/`
- `flatpak-deps-creator.py` Dependencies generator

#### At `build_cmds/`
- `windows.txt` Windows-specific build template
- `linux.txt` Linux-specific build template

#### At `dependencies/`
- `flatpak.txt` Flatpak specific deps
- `linux.txt` Linux specific deps
- `windows.txt` Windows specific deps
- `requirements.txt` All deps used in the code

## Cloning and getting started
We recommend to use `Git` to version control your fork/clone and to manage the project.

> [!Warning]
> If you don't have `Git` yet, please install it first then resume.

#### Fork the repository first
> [!Note]
> Do not go directly to cloning, please fork first or else you'll have issues when opening a PR
1. Go to the `code` tab in the repository
2. Click "Fork"
3. Create the fork

#### Clone your fork locally
Make sure `Git` is installed.
```bash
git
```
If this outputs anything except than an error like this `bash: command not found` or `No such file or directory` then it is installed and working properly.

Clone the repository locally
```bash
git clone https://github.com/username/Antimatter.git
```
A new folder called "Antimatter" should appear depending on where you ran the command.

#### Install dependencies
Go to `dependencies/` and open a terminal to run this command:
```bash
pip install -r requirements.txt
```
On Linux, it is better to run this instead:
```bash
pip install -r linux.txt
```
This avoids the `pywinpty` dependency install since it is windows-only

### Testing and running
#### Testing full project
All contributors are advised to test their changes before submitting a PR.
To test your changes go to the `src/` folder and run:
```bash
python3 main.py
```
On windows you may want to run instead this:
```bash
python main.py
```
> [!Important]
> Always test changes from `src/` folder, never from the root directory.
#### Testing flathub build only
> [!Note]
> Testing flathub builds only works on Linux. You simply can't do that on windows unless if using `wsl` or a Virtual Machine.
Start by gathering `flatpak-builder`, then run:
```bash
flatpak-builder --install --user --repo=repo build Flatpak/io.github.comicalsoftwares.antimatter.json --force-clean
```
## Pushing/Pulling changes and keeping forks updated
#### Syncing forks & Pulling remote changes
Antimatter can be really active time to time, so make sure to always have the latest commits pushed to the repo by checking your github fork. If you're behind with a few commits then please "Sync" your fork then on your terminal run (from the Antimatter folder):
```bash
git pull
```
Make sure to fix conflicting changes and stuff before continuing your work/submitting a PR.

#### Pushing to your fork
Every time when you finish implementing/fixing, run these commands to push your changes to your own fork:
```bash
git add .
```
```bash
git commit -m "Your commit message here"
```
```bash
git push origin main
```

## Contributing and opening PRs
Before opening a PR, please make sure that your changes:
- Implements or improve features from the roadmap
- Doesn't break the app
- Doesn't add all roadmap features at once (We'll consider this a breaking change and close your PR)
- Are tested

> [!Important]
> If your changes don't meet the criteria above, then your PR will be closed.

_Also read our [contributing guidelines.](https://comicalsoftwares.github.io/Antimatter/#docs/Contributing-Guidelines) for more information about contributing._

## Translating the app
We **really** need translators, so here's a quick guide on how to improve/add a language into Antimatter.
### Improving an existing language
Go to `src/locales`, chose your language and start improving. We structured existing `.json` files to make it easy for newcomers and seasoned translators to get started.

Every translation file has a key and a string, the key **must not be changed** (it generally looks like this: `menu.git` or `menu.file`), the app looks for these keys while the `.json` returns it's humanly-readable translated text (which is the string)

**Quick example**: This is an example of how a `src/locales/*.json` file looks like
```json
{
  "common.close": "Close",
  "common.error": "Error",
  "common.success": "Success",
  "find.placeholder": "Find",
  "find.replace_placeholder": "Replace with",
  "find.match_case": "Match case",
  "find.prev": "Previous (Shift+Enter)",
  "find.next": "Next (Enter)",
  "find.close": "Close (Esc)",
  "find.replace": "Replace",
  "find.replace_all": "Replace all",
  "find.no_results": "No results",
  "find.replaced": "{count} replaced",
  "ctx.copy": "Copy\tCtrl + C",
  "ctx.cut": "Cut\tCtrl + X",
  "ctx.paste": "Paste\tCtrl + V",
  "ctx.select_all": "Select All\tCtrl + A",
  "ctx.find": "Find\tCtrl + F",
  "ctx.replace": "Replace\tCtrl + R",
  "ctx.completions": "Show Completions"
}
```
> [!NOTE]
> This is just an example extracted from the `src/locales/en.json` file. This is NOT a real template.

#### Adding a new language to Antimatter
It's actually very easy to translate Antimatter into another language.

1. Start by copying the `en.json` file in `src/locales/`.
2. Edit the file, translating english text into your language.
3. Save the file as your **language's locales**.
4. Go to `src/i18n.py` and add your language inside the `SUPPORTED LANGUAGES` dictionary at the top of the file, make sure your language is the last one.