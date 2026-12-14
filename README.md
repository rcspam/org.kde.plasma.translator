# ![Translator Widget](contents/images/icon.svg) Translator - KDE Plasma 6 Widget offline translator

A Plasma 6 desktop widget that provides a graphical interface for translating text.

This is a **port to Plasma 6 / KDE 6** of the original [Translator widget](https://www.pling.com/p/1395666/) created by **Driglu4it** for Plasma 5, which has not been updated since 2021.

It still works like the original, with translate-shell (Google, Yandex, Bing, Apertium).

But it can now also translate **fully offline** with your own servers: [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate), a free translation server running on your own machine, or a local LLM server (Ollama, LM Studio). Your text never leaves your computer.

![Translator](screenshot.png)

## Features

- Translate **fully offline** with your own servers: LibreTranslate, or LLMs through Ollama or LM Studio (see below)
- Online services too: **Google**, **Yandex**, **Bing** and **Apertium** through translate-shell, DeepL, or any OpenAI-compatible API
- Translate text between 160+ languages
- Translate the text selected in any window with a global shortcut, in the right direction: press it twice (a single press opens the widget to type)
- Auto-detect source language
- Auto destination: into your native language, or into a second language for texts already in yours
- Definitions and alternative translations for a word or a short phrase (Google)
- Text-to-speech (TTS) pronunciation
- Clipboard integration (copy/paste)
- Swap source and destination languages
- Pin popup window to keep it open
- Searchable and reorderable language list in settings
- Keyboard shortcuts for all actions

## Requirements

- **KDE Plasma 6**
- For offline translation, a server on your machine: **LibreTranslate**, or an LLM through **Ollama** or **LM Studio**
- **translate-shell** (`trans`), only for the Google, Yandex, Bing and Apertium engines and for pronunciation. Not needed if you only use your own servers.

### Install Offline translation servers

Nothing leaves your computer. Pick one:

- **LibreTranslate**: a free translation server, started with Docker. Light and fast, one model per language pair. See [LibreTranslate on your machine](#example-libretranslate-on-your-machine).
- **An LLM**: [Ollama](https://ollama.com) or [LM Studio](https://lmstudio.ai) with a translation model such as TranslateGemma. Better with long or idiomatic texts, heavier to run. See [an LLM with TranslateGemma](#example-an-llm-with-translategemma).

Then add the server in the **Servers** tab and pick it as engine in the **General** tab.

### Install translate-shell for online translation

```bash
# Arch Linux / Manjaro
sudo pacman -S translate-shell

# Debian / Ubuntu
sudo apt install translate-shell

# Fedora
sudo dnf install translate-shell

# openSUSE
sudo zypper install translate-shell
```

## Usage

### Global shortcut

Set the key in right click > Configure > Keyboard Shortcuts. Plasma gives a widget only one global shortcut, so this key does two things:

| You press        | What happens                                              |
| ---------------- | --------------------------------------------------------- |
| Once             | The widget opens, with the cursor in the input: type away |
| Twice, quickly   | The text selected in any window is translated in a small window |

**General** > **Global shortcut** swaps the two, if you translate selections more often than you type.

A single press acts after a short delay, the time to make sure no second press follows. That delay is your system's double-click interval (System Settings).

### Translate the selected text

Press the global shortcut twice (once if you swapped the two). The selected text is translated this way:

- a text in any other language is translated into your native language
- a text already in your native language is translated into the target language chosen in the widget (the second language when that target is **Auto**)

Your native language is the system language unless you pick another one in the settings (**General** > **Native language**), for example when your desktop is in English or in a language you are learning.

At the top of that window, **Source** shows the text that was translated and its language. Expand it to edit the text and translate again (**Translate** or `Ctrl+Enter`), or pick the source language when the detection got it wrong. The **Destination** menu of that window picks another language by hand and translates the text shown in **Source**. Reading the selection needs **wl-clipboard** on Wayland, or **xsel** on X11 (package names are the same on the distributions above).

### Auto destination

The first entry of the widget's **Destination** menu, **Auto** (the default), does the same in the widget itself: a text is translated into your native language, or into your second language when it is already in the native one. The second language is set in **General** > **Second language** (English by default), and the menu shows both, for example "Auto (Russian / English)".

## Translation servers

The **Servers** tab of the settings adds your own translation servers. Each one then shows up as an engine in the **General** tab. Supported types:

| Type | Examples | Languages |
|------|----------|-----------|
| LibreTranslate | self-hosted Docker, public instances | read from the server |
| DeepL | official API, free or pro key | read from the server |
| DeepLX | self-hosted DeepL proxy | DeepL's list |
| LLM (OpenAI-compatible) | Ollama, LM Studio, OpenAI, Mistral, Groq… | all |
| Custom | any HTTP API | all |

The **Test** button translates "Hello world" and refreshes the server's language list. Languages a server does not offer are greyed out in the General tab.

For a custom server, the URL, headers and body accept these placeholders: `{text}` `{source}` `{target}` `{source_name}` `{target_name}` `{api_key}`. The result path points into the JSON answer (`translatedText`, `data.translations.0.text`…); leave it empty when the server answers with plain text.

### Example: LibreTranslate on your machine

[LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) is a free translation server that runs offline. Start it with Docker, loading only the languages you need (the first start downloads the models and takes a few minutes):

```bash
docker run -d --name libretranslate --restart unless-stopped \
  -p 127.0.0.1:5000:5000 \
  libretranslate/libretranslate --load-only en,fr,de,es,it
```

In the **Servers** tab: **Add**, type **LibreTranslate**, address `http://localhost:5000` (the default), no API key. Press **Test**: the server's languages are loaded, and the others are greyed out in the **General** tab. Then pick the server as engine in the **General** tab.

![LibreTranslate server settings](screenshots/servers-libretranslate.png)

### Example: an LLM with TranslateGemma

[TranslateGemma](https://ollama.com/library/translategemma) is a Gemma model trained for translation. The default size (4B) is a 3.3 GB download; it runs on the CPU, faster with a GPU. With [Ollama](https://ollama.com):

```bash
ollama pull translategemma
```

In the **Servers** tab: **Add**, type **LLM (OpenAI-compatible)**, address `http://localhost:11434/v1` (the default), then type `translategemma:latest` as **Model**, or pick it from the **Installed models** menu next to it. Keep the **Instructions** as they are: this default prompt is TranslateGemma's own format, and it works with general-purpose models too. An LLM translates into any language, so all languages stay available.

![TranslateGemma server settings](screenshots/servers-translategemma.png)

The **Instructions** accept these placeholders: `{text}` `{source_name}` `{source_code}` `{target_name}` `{target_code}`. Without `{text}`, the text is added at the end. To change how the model translates, add a sentence to the default prompt, right before "Please translate". Tried with TranslateGemma into French:

- Casual tone (the default is formal): `Use a casual tone and address the reader with "tu".`
- Your own terms: `Translate "panel" as "tableau de bord" and "widget" as "composant graphique".`

The default prompt already keeps line breaks, lists, Markdown and code.

The same type works with LM Studio, or with online APIs such as OpenAI, Mistral or Groq: set their address, an API key and a model name.

## Installation

### From Discover or the KDE Store

Right click on the desktop or a panel > **Add or Manage Widgets** > **Get New Widgets** > **Download New Plasma Widgets**, then search for "Translator". Pick the one by **rcspam** (version 6.x): the Plasma 5 widget by Driglu4it (0.8) shows up too and does not work on Plasma 6.

The widget is also on the [KDE Store](https://store.kde.org/p/2350395). Once installed this way, Discover shows its updates.

### From .plasmoid file

Download `org.kde.plasma.translator.plasmoid` from the [latest release](https://github.com/rcspam/org.kde.plasma.translator/releases/latest), then:

```bash
kpackagetool6 -t Plasma/Applet -i org.kde.plasma.translator.plasmoid
```

### From source

```bash
git clone https://github.com/rcspam/org.kde.plasma.translator.git
cd org.kde.plasma.translator
kpackagetool6 -t Plasma/Applet -i .
```

### Update

```bash
kpackagetool6 -t Plasma/Applet -u .
```

> **Warning for 6.0.0 users:** do **not** click the "Update" button in the
> widget settings. In 6.0.0 it points to the old Plasma 5 package (0.8) and
> would break the widget. Update through Discover, "Get New Widgets", or the
> command above instead. If you already clicked it, reinstall the widget from
> the store or from this repository. Fixed in 6.0.1.

### Uninstall

```bash
kpackagetool6 -t Plasma/Applet -r org.kde.plasma.translator
```

## Keyboard Shortcuts

These work while the widget is open. The key that opens it, or translates the selection, is the [global shortcut](#global-shortcut).

| Shortcut     | Action            |
| ------------ | ----------------- |
| `Ctrl+Enter` | Translate         |
| `Ctrl+S`     | Swap languages    |
| `Ctrl+V`     | Paste into source |
| `Ctrl+C`     | Copy translation  |
| `Ctrl+P`     | Pin/unpin popup   |
| `Esc`        | Clear all text    |

## Changelog

### 6.3.1

- Fixed: on a panel, outside the system tray, the icon no longer stretches along the panel. It stays square, on horizontal and vertical panels, and sharp at any size (issue 12, thanks to gldio).

### 6.3.0

- New: the global shortcut opens the widget with the cursor in the input, to type a text without the mouse. Press it twice to translate the selection. **General** > **Global shortcut** swaps the two, for those who want the selection on a single press (idea from MurzNN, PR 11).
- Changed: a shortcut set before this version now opens the widget on a single press. Press it twice, or swap the two in the General tab, to translate the selection as before.
- Fixed: with an LLM and the Auto destination, a text already in your language that the model rewords (accents added, a capital fixed) is now recognized, and translated into your second language.

### 6.2.0

- New: the selection window shows the text that was translated, with its language. Expand **Source** to edit the text and translate again, or to choose the source language.
- Google and Bing give the source language with the translation: no separate detection request any more.
- Fixed: the selection window stays above other windows, so a new shortcut no longer seems to do nothing while the previous window sits behind the app (issue 7). On Wayland this goes through a small KWin script; it can be turned off in the General tab.
- New: a word or a short phrase also shows its definitions and alternative translations, under the translation (Google; can be turned off in the General tab). Copy, Listen and Swap keep the translation alone.

### 6.1.4

- New: an Auto entry in the widget's Destination menu, now the default. A text goes into your native language, or into your second language when it is already in the native one. The second language is a new setting (General tab, English by default). A destination language you had chosen stays as it is.
- New: Autodetect source is on by default.
- New: French translation.
- Fixed: with the built-in engines and Autodetect, the Source menu showed raw color codes ("[1mEnglish") instead of the detected language, and could keep the language of a previous text.

### 6.1.3

- New: a Native language setting (General tab) for the selection shortcut, for when the system language is not yours (English desktop, language you are learning). By default it keeps the system language and shows which one it is.

### 6.1.2

- Fixed: the update checker never read the installed version, so the settings always showed "Update is available".
- Fixed: an empty area at the top of the settings when no update is available.
- Fixed: the "at least two languages" hint was dark on dark themes.

### 6.1.1

- Fixed: the Changelog button of the update banner opened the page of the old Plasma 5 widget. It now opens the release notes on GitHub.

### 6.1.0

- Your own translation servers: LibreTranslate, DeepL, DeepLX, LLMs through any OpenAI-compatible API (Ollama, LM Studio, OpenAI, Mistral, Groq…) and custom HTTP APIs.
- The selection shortcut works on Wayland (through wl-clipboard), and says which package is missing when it cannot read the selection.
- The selection shortcut picks the direction by itself: a text already in your system language goes to the widget's target language. It works the same with every engine, local LLMs included, without any extra detection service.
- The translation window opens at once with a spinner (useful with slower LLMs), and its Destination menu shows the language the text went to.
- Fixed: a text containing `$(...)` or backticks could run commands through the shell.
- Fixed: a text starting with `-` was read as a translate-shell option and came back empty.
- Fixed: Chinese and Norwegian system languages were not recognised.
- Fixed: the update checker offered any store version different from the installed one, older ones included.

### 6.0.1

- Fixed: the update button installed the old Plasma 5 widget (0.8) and broke the widget.

## Changes from Plasma 5 to Plasma 6

This port includes the following changes to make the widget compatible with KDE Plasma 6:

- **metadata.desktop** replaced by **metadata.json** with Plasma 6 fields
- Root element migrated from `Item` to `PlasmoidItem`
- All QML imports updated to Qt6 (no version numbers)
- `PlasmaCore.DataSource` replaced by `Plasma5Support.DataSource`
- Theme colors migrated from `PlasmaCore.Theme` to `Kirigami.Theme`
- Units migrated from `PlasmaCore.Units` to `Kirigami.Units`
- Controls migrated from QtQuick.Controls 1.x to QtQuick.Controls 2 (`QQC2`)
- SVG rendering migrated from `PlasmaCore.SvgItem` to `Image` + `ColorOverlay`
- MediaPlayer updated for Qt6 API (`audioOutput`, new signal names)
- Connections blocks updated to Qt6 function syntax
- Config page language table rewritten (TableView 1.x replaced by ListView)
- `XmlListModel` replaced by `XMLHttpRequest` for update checking
- Clipboard handling reworked for Qt6 focus model

## Credits

- **Original author:** [Driglu4it](https://www.pling.com/p/1395666/) (Plasma 5 version)
- **Plasma 6 port:** rcspam
- **License:** MIT
