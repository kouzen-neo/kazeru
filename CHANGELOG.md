# Changelog

All notable changes to KZRS, newest first.

## 1.5.8 (2027-01-01)

### New
- **PSD export (Pro)**: File > Export > PSD writes a ZIP with one PSD for each page, to finish it in Photoshop. Text
  stays text that can be edited, with outline, shadow and glow as layer styles; bubbles, pictures, paint, the
  cleaned page and the original are on layers of their own. Also `kzrs export --psd`, and for agents.
- **PSD export: what it holds.** The original text of each box comes along as hidden text layers, to compare it with the
  translation (read with Local OCR), and the ZIP has a folder with the fonts of the text to install. The export
  window can leave these and the original page out, or put bubbles and pictures into the cleaned page
  (`--leave-out` on the command line).
- **PSD files are safer to paint on.** The cleaned page and the original are locked, with an empty "Retouch" layer over
  them. The files say that their colours are sRGB. An agent no longer writes over a `.psd` that is already there.
- **Local OCR reads Russian, Ukrainian and Thai** with two extra models (8 MB each, Settings > Models). They are
  optional and no part of the Local OCR download. Once there, Kazeru notices the language by itself. Without the
  one for Russian and Ukrainian, the log of a translation points it out when a chapter looks like one of them.
- **Clone stamp** in the Editor (S): click what to copy, then paint it over another place, for example to mend
  screentone. The copy lies on the paint layer, so it can be undone or erased and the page under it stays as it was.
- **All AI providers in the Translate menu.** The menu on the AI card lists every provider that Settings has, also
  Kazeru Local and Offline translation. One that is not set up says what it needs: choosing it opens Settings for
  the key, or the download is offered when you translate.

### Changed
- **The bar over the page is gone while you select** (Center in bubble and lining boxes up). Both are in the
  right-click menu, and the page keeps the room. The bar of the other tools has no line under it anymore.
- **Kazeru no longer asks you to download LaMa** before a translation, in the Editor or through agents. Hayai, which
  comes with Kazeru, cleans the art. LaMa is still there for who wants it: download it under Settings > Models, or
  pick it under Inpainting. If you already have it, nothing changes.
- **Hayai loads when Kazeru opens**, in the background, and translating, the Editor and agents share it. The first
  page no longer waits for it.
- **Local OCR reads Korean better**, and Spanish, French, German and Portuguese too, with a new model of the same size.
  If you already have Local OCR, Kazeru offers the new model (14 MB) and reads with the old one until then.

### Fixed
- **Text stays in place while you type on the page.** It moved up a little, could break its lines elsewhere, and a
  white box behind it covered the line of the balloon. Now it has the lines, the height and the outline it is drawn with.
- **A bubble added to a box on a balloon has the size of that balloon**, not 18% more. Switching the text between box
  and oval keeps the size of the bubble; the text box changes instead.
- **The header of the Pages panel** fits the narrow panel: the number of pages is next to the title, the name of the
  chapter takes one line.
- **Typing on the page:** the Translation field on the right showed the selection without the first letter of a
  wrapped line. It was selected all along; now it shows.

## 1.5.7 (2026-12-31)

### Fixed
- **Hearts and other symbols** such as ♡ ♥ ♪ ★ were drawn as an empty box in fonts that lack them. They now come
  from a font that has them. The page check also names symbols no font can draw.
- **Agents (MCP): no more text on white boxes first.** With LaMa installed, a page showed the translation on plain
  patches and was cleaned afterwards. It now appears once, already cleaned.
- **White remains around erased narration.** Lettering with a white outline over a wall or another light background
  left the shape of its lines behind. The outline is now found there too, and the lines are erased as one area.
  Erasing boxes in the Editor now finds the lettering the same way as Translate, so it gives the same result.
- **Large captions were skipped** as if they were sound effects. Lines of large words are now read and translated;
  logos and sound effects still stay as drawn.
- **Tiny text in a roomy balloon** that runs into another one: the text now gets the whole balloon.

### New
- **Agents (MCP) need fewer steps for a chapter.** Handing in a translation also brings the next pages, corrections
  of several pages go in one call, and Kazeru itself mends text that is too large or sits wrong in its balloon.
- **Agents stop when the translation is done** and ask whether you want a check or an export, instead of checking
  by themselves.

### Changed
- **Agents (MCP)** follow the inpainting chosen in Translate: with Hayai they clean pages with Hayai, also when LaMa
  is installed. The original lettering is erased while the agent still translates, so its pages are ready
  sooner. Pages it already looked at are not searched for text again.

## 1.5.6 (2026-12-30)

### New
- **Indonesian interface.** Settings > General > Language: System, English or Indonesia. System follows the
  computer. Common technical words stay English, and the language pages are translated into is still chosen
  in Translate.
- **Hayai inpainting** comes with the app and cleans lettering off art and screentones without a download. It is
  now "Fast" in Translate and in the Editor. LaMa stays as "Accurate" for faces and dense patterns, and Auto uses
  it when it is installed.
- **Japanese is read much better by Local OCR,** handwriting and sound effects included, by a reader made for
  manga. Text on the page is found by a detector trained on manga, which helps the other languages too. Local OCR
  from before has to be updated (10 MB): the app asks when a translation needs it.
- **Type in the box on the page.** Double-click a box in the Editor and its text can be edited right there, in its
  font, size and color. Tab goes on to the next box; Esc or a click outside ends it. New text boxes open the same way.

### Changed
- Translating no longer asks about LaMa each time. It is asked for only when Accurate is chosen and LaMa is not
  there.

### Fixed
- Text that disappeared: a bubble is no longer erased when the translator sends back only marks for its words; it
  is asked again. Drawings and sound effects misread as a single letter or number stay as drawn.
- Bubbles that Local OCR could not read get a second try, enlarged and with more contrast.
- Tiny text: a narrow text box grows into the free space of its bubble, and words joined by marks
  ("Setan...bunuh!", "Benar-benar") can go on the next line. Text never gets too small to read; what does not fit
  is in the Review list.
- Chinese lines are joined without a space, so sentences reach the translator whole.
- The Review list no longer says "Text does not fit" about some texts that do.

## 1.5.5 (2026-12-29)

### New
- **Offline translation** from English into Indonesian: works without internet, and steps in when Google
  Translate, Bing, Yandex and DeepL do not answer. An optional 47 MB download in Settings > AI provider; it
  needs Local OCR. It is simpler than an AI. Model: Opus-MT by the University of Helsinki (Apache 2.0).
- **Backup and restore** in Settings > Storage: your settings, glossary, learned names, text styles, translation
  memory and added fonts in one file, for a new computer or a reinstall. API keys and projects go in if you
  choose them. Restored projects come as new ones; nothing is overwritten.
- **Agents translate by themselves.** An AI agent connected to Kazeru reads the bubbles with its own model
  and sets its translation in: no API key needed. It gets small pictures of the bubbles, not whole pages,
  hears at once what does not fit, and a long chapter can be continued in a new session.
- **Watch agents at work.** Changed boxes light up, the Pages panel marks the page being worked on and the
  finished ones, and the badge says how far the chapter is. Notices lead to a new project, the glossary or an
  exported file. Settings > Agents: Off, Notify or Automatic (the app goes there by itself while you are away).
- **Antigravity** joins Claude Code, OpenCode and Codex in Settings > Agents: one click adds Kazeru to it.
- **Setup prompt** in Settings > Agents: pick your agent, look at the prompt and copy it, and the agent adds
  Kazeru by itself. "Other" is for agents not in the list.
- **More agent tools:** edit many boxes at once, check a whole chapter, find and replace, the glossary, arrange
  pages, .kz files, and undo.
- **Agents check and repair their pages:** two balloons that ended up in one box are split, boxes are centered in
  their balloon, and a smudged box is erased again from the original. A box that still does not fit after two tries
  is left to you and named. They follow the genre and instructions under Settings > Prompt.
- **LaMa when it is missed:** an agent that finds lettering on art filled the quick way asks you, then downloads the
  model itself.
- **Command line:** `kzrs export` writes and `kzrs new` opens .kz files, and `kzrs translate --auto-fonts` picks
  fonts by how a line is said.
- **Automatic fonts.** With an AI provider, each line can get a font that fits how it is said: serious,
  shouting, sad, thoughts or horror. Off at first; turn it on in Settings > Output, where a sample page
  shows the fonts and each one can be changed, also to a font of yours. A page uses four fonts at most.
- **All capitals:** Settings > Output letters every translation in capitals, like most printed comics. Off at
  first; a single box can still be changed in the editor. On the command line: `kzrs translate --caps`.
- **Five fonts:** Caveat Brush, Creepster, Grenze Gotisch, Share Tech Mono and Sriracha.
- **Arrange the pages of a chapter.** In the Editor's Pages panel, drag a page to another place, add
  pictures as pages (a credits page before page 001 becomes 000), or replace a page's picture. A picture
  dropped on the Editor can become a page too. Ctrl+Z undoes each of these.
- **Export as ZIP,** with the same choices as CBZ.
- **WebP pages** in CBZ and ZIP exports: a new Page format choice, made for uploading to the web.

### Changed
- **Sharing the AI provider with agents** now shares the others you set up as well, so they can take over
  when the first one does not answer.
- **One Export window.** CBZ, ZIP, PDF and .kz project are chosen in the window instead of four menu rows, and
  the last choice is remembered. The Editor has an Export button at the top.
- **Several chapters at once** can be exported as any of these, not only as CBZ (Projects, select, Export).
- **Translating boxes again in the Editor** sends the dialogue before them along, as a chapter
  translation does. It follows the "Keep recent dialogue as context" setting.
- **Settings is a page now,** laid out like the other screens instead of a small window over them. Escape,
  Ctrl+W or the gear lead back to where you were. Lists, fields and numbers look the same everywhere.

### Fixed
- **Two balloons that run into each other** get their text in the middle of each one. Before, one text could take
  the whole balloon and the other sit against its edge, also when the detector missed a part of the balloon.
- **Agents hear where text sits wrong** without asking for pictures: off the middle of its balloon, over another
  text, or over the outline of its balloon. `place: auto` keeps to the box's own balloon.
- **Text an agent sets** goes in the body of its balloon, as in a chapter translation, and erasing leaves the outline
  of the balloon whole. Two captions as close as their lines are told apart by where their lines center.
- **Adding Kazeru to OpenCode 1** from Settings > Agents works again; it failed on an option only OpenCode 2 has.
- **Codex** no longer gives up on a long translation after a minute (press Remove, then Add, once).
- **A box you are editing** is no longer replaced when an agent changes the same page: agents leave it alone, and
  what you had not saved stays. The same goes for glossary terms an agent adds while the Glossary is open.
- **Google Translate, DeepL and Yandex without a key** answer "too many requests" far less often: requests
  keep a distance, a busy service is asked again after a few seconds, and Google gets a whole page in one request.
  When a service cannot be reached, the message says that the network, a VPN or an ad blocker may block it.
- **Google Translate without a key** works on networks where Google turned it down every time, even after days
  without use. When a service turns the connection down, the message says so, and DeepL, which does it most, is asked last.
- **Translating boxes in the Editor** goes on with the next provider when the chosen one does not answer, as
  a chapter translation does, and says which one took over.
- **The Redo button** also works after a page delete was undone; before, only Ctrl+Shift+Z did.
- **A page picture changed in another program** is no longer drawn over without a word. With another size,
  the Editor asks which one to use; otherwise a copy is kept in the chapter's `.kzrs/trash/replaced`.
- **Half-downloaded JPEG pages** are reported as failed ("the picture is incomplete, download it again"),
  instead of being translated with a gray lower half.
- **Test connection** in Settings answers from every screen, not only when opened from Translate.

## 1.5.0 (2026-12-23)

**Before you update:** pages that use the new bubble shapes do not open in Kazeru 1.4.0 and older.
Update every computer you share projects with. Projects made before open as always.

### New
- **16 bubbles and shapes.** Soft, Scream, Wavy and Radio join the bubbles; Cut corners, Slanted,
  Ribbon, Hexagon, Diamond, Heart and Star come as shapes. Lines can be solid, dashed (whispers) or
  double. **Drag on the page** to draw one at the size you want, and change its shape any time in the
  Edit tab or by right-click.
- **Project files that also open on Android.** Export as .kz project saves a chapter with every box,
  bubble and picture still editable; Kazeko, the Android app, opens and writes the same files. Files
  made before (`.kzrs`) still open. On Windows and Linux (with `install.sh`) a double click opens them.
- **Lettering in more languages.** Korean, Chinese, Thai, Hindi, Arabic and Russian are drawn as
  letters, not as empty squares, with two new comic fonts: **Jua** (Korean) and **ZCOOL KuaiLe**
  (Simplified Chinese). Arabic joins and runs from right to left, Chinese, Japanese and Thai break
  lines by their own rules, and long words are split by the rules of their language.
- **New Translate page.** Language, translator and output folder in one column, the pages as
  thumbnails beside it, and a button that counts the pages and says what leaves the computer.
- **New Settings window, with search.** Sections on the left, one clear row per setting. Press `/` to
  find a setting by name or by a related word; Ctrl+K finds them too.
- **Arrange boxes.** Select several boxes or pictures and the top bar lines up their edges or centers,
  evens out the gaps, or gives them one size. **Center in bubble** puts text in the middle of its bubble.
- **Update window.** A newer version opens a window at the start with what is new, and Get the update,
  Later or Skip this version. It never covers a page you work on.

### Editor
- **All lettering in one place.** Font, size, style, alignment, spacing, colors and letter case are in
  one **Typography** section under the translation. With several boxes selected, fields that differ
  show **Mixed**, and a change touches only that field.
- **Layers and Review.** Layers has a filter, groups and `···` menus. Review is a small button in the
  status bar (`N issues · F8`), and minor findings are hidden by default.
- **Clearer tool rail.** Select, then what you add to the page, then what changes it. Erase is one
  button: choose Brush or Area above the page. The keys are the same as before.
- **More room for the page.** The row above the page shows only while a tool has settings, and the page
  no longer moves when it comes and goes.

### Interface
- **Soft Monochrome theme** with a neutral accent by default; **Amber** is still in Settings. Text boxes
  keep a color each, so they are easy to tell apart.
- **Tidier start screens, menus and shortcuts.** Translate, Editor and Reader start the same way, every
  menu has one look, and the shortcuts are one list with a search.
- **Clearer first start.** The welcome tour picks the theme and says exactly what is sent to the
  translator. **Google Translate** is the choice without a key, because DeepL often turned the first
  request down.
- **Glossary.** Removing a term can be undone, and the list uses the whole window.
- **Simpler Pro window**, and clearing the cache or removing a model asks for a second click.

### Translation
- **A page nobody translated is a failed page.** It is listed with the reason, and Retry takes it up
  again. One bad page no longer ends the whole chapter.
- **No waiting for hours.** When a service's daily quota is used up, the next translator takes over.
- **Current models.** The defaults of Anthropic, OpenRouter, Zen and OpenCode Go had been removed by
  those services and are replaced, also in saved settings.
- **More services work.** Settings a model does not accept are left out, a refused answer says why, and
  custom addresses that end in `/v1` or `/v4` work.
- **Chapters of the same name** from different series get folders of their own.
- **Kazeru Local.** The window does not freeze while the model loads, and the start can be cancelled.
- **AI agents** can translate with models that read no pictures; the bubbles are read on the computer.

### Fixed
- **Cleaner erasing.** Outlined lettering goes with its outline, small specks no longer stay behind, and
  labels beside a bubble keep their text.
- **Your work is safe.** A crash or a full disk leaves no half page, project or setting. A page that
  cannot be saved stays open with its changes and says why.
- **Keys stay in the open window.** Delete, Escape or Tab in Settings no longer also act on the page
  behind it, where Delete removed the selected box.
- **Pages of one chapter keep their own files.** A picture or paint added to one page could replace
  that of another, and `001.jpg` and `001.png` shared their edits.
- **Sharper PDFs.** An A4 page is read at 1447 x 2048 instead of 893 x 1263, and long strips are no
  longer squeezed.
- **Books and exports.** One damaged picture is one failed page instead of a refused book, and an export
  has every page and chapter.
- **Editor.** A picture pasted on another page shows there, "Save page as" onto the page itself no
  longer empties it, and zooming with the keys keeps the middle of the page in place.
- **Reader.** Turning pages no longer waits for a slow page.
- **Safety.** Project files from others cannot reach outside their folder, downloaded models are checked,
  and on Linux and macOS only you can open the folder with your API keys.
- **Linux.** `install.sh` works from a folder with spaces and on systems without a menu cache.

## 1.4.0 (2026-12-15)

### Interface
- **Calmer look.** Refined dark and light palettes with clear surface steps, tabular digits in
  Inter so numbers stay steady, Material Symbols editing icons (filled when active), a top mode
  capsule, a floating tool rail, joined segmented controls, and a foldable bottom panel.
- **Right-column tabs.** The editor's right column is now organized into **Edit**, **Layers**
  (with the page navigator), and **Review**. Selecting a box on the page switches to Edit, and
  page thumbnails show review counts.
- **Right-click menus everywhere.** The box, page, and layer menus also open from `···` buttons,
  and the main bar adds **Text** and **Page** menus. Whole-page actions in the inspector now
  appear only on chapters created by hand; **About** shows clean links.
- **Clearer text controls.** Font, size, spacing, and formatting controls are grouped once per
  scope with named fields, and the size box accepts typed numbers cleanly.
- **Welcome tour.** First start offers **Google Gemini** first (with a direct link to Google AI
  Studio) and **DeepL (no key)** as the no-key option, with a fixed-height layout and an inline
  connection test.

### Translation & Detection
- **Keyless machine translation.** **DeepL**, **Google Translate**, **Bing**, and **Yandex** are
  separate providers without an API key; they read bubbles locally with OCR and back each other
  up as fallbacks. OpenAI-compatible services are grouped under one picker entry.
- **Touch-up & detection.** Touching balloons are split more cleanly while thin art specks are
  dropped and sound effects stay separate. The **Review** tab also flags text drawn much smaller
  than its box or the rest of the page, and refreshes automatically after background rescans.
- **Comic fonts.** Added more OFL comic fonts with **Dekko** as the default box font and
  **Balsamiq Sans** improved for narrow bubbles. Auto letter case keeps text as typed, missing
  glyphs fall back cleanly, and Manga Temple was removed.

### Fixed
- **macOS:** Control-click works as right-click throughout the app.
- **Security & reliability:** Gemini API keys are sent in headers instead of URLs and thinking
  parts are skipped; failed OCR translation calls no longer persist as `SKIP`; multi-box erase runs
  sequentially in one undo step; letter-case cycling and onboarding test switches no longer misfire;
  EPUB/ZIP/PDF imports guard against multi-byte UTF-8 path panics, oversized entries, and duplicate
  archive names.

## 1.3.1 (2026-12-05)

### Fixed
- High-resolution pages need far fewer requests: large bubbles are sent as many to a request as
  fit at full size, instead of two at a time. A 9-page chapter of 2900 px pages went from 29
  requests to 13, which matters on free API plans with a per-minute limit.

## 1.3.0 (2026-12-04)

### Kazeru's own detector
- Kazeru now finds bubbles and text with its own text-segmentation model. Kazeru Fast (7.6 MB)
  comes with the app and is the default; Kazeru Accurate (18 MB) is an optional download for dense
  or overlapping text. Both find speech bubbles and text outside bubbles in one pass.
- Touching and overlapping bubbles are split into separate boxes, and leftover pieces of text
  inside bubbles are no longer reported as free text.
- Kazeru Fast and Accurate build each box from a paragraph of text, so two bubbles that touch are
  no longer translated as one, a sentence is no longer translated twice when a box reached into
  the next bubble, and a balloon with several sentences gets one box per sentence. Bubbles the
  model only half saw (faint, tinted or with holes) are found from the page itself.
- With Kazeru Fast and Accurate, text outside bubbles is always translated; the "Translate text
  outside bubbles" setting now applies to Kazeru Old only and is shown only when it is chosen.
- The old detector stays available as Kazeru Old (YOLO, 50 MB download). It is no longer inside
  the installer, so the download is smaller.
- Model downloads can be paused and resumed, continue after an interruption, and show their speed
  and time left.

### Translate panel
- **Kazeru Local**: translate on this computer with KazeGemPT, without an API key or an
  internet connection once downloaded. Pick Q4_K_M (fastest), Q5_K_M, Q6_K or Q8_0 (most accurate)
  in Settings > AI provider; Kazeru downloads the model and the llama.cpp runtime, runs it on the
  graphics card when it can (Vulkan on Windows and Linux, Metal on macOS) and stops it when it is
  idle. Bubbles are read with Local OCR.
- Paste a screenshot or an image copied in a browser with Ctrl+V (Cmd+V on macOS) to translate it
  as a page; pasted pages make a project named "Pasted".
- The Detection card has the Model, Detection (Auto, Vision, OCR only) and Inpainting (Auto, Telea,
  LaMa, Off) choices in one place, with sizes and a download prompt for the ones you do not have
  yet. Settings > Output no longer repeats them. A closed menu shows the name only; the sizes are
  in the open list.
- The status chip at the bottom right is now "Loaded models", with the names and sizes of the
  models loaded now and their total; models that load on first use are not listed.
- Translating without LaMa offers it each time (cleaner on artwork, screentones and colour, but
  slower), with **Continue with Telea** (fast, fine on plain bubbles). The Erase brush and models
  that cannot read images offer LaMa or Local OCR when it would help, with an option to continue
  without it.

### Lettering and cleaning
- LaMa starts loading in the background when a translation starts, instead of when the first
  page reaches cleaning, and stays loaded for the next translation; Loaded models lists it once
  it is loaded.
- Text is centred in the bubble's real shape (tails are ignored), lines are balanced so a last
  line is not a single word, and text sizes stay consistent across a page. Text over busy art gets
  a stronger outline.
- Erasing text outside bubbles covers the whole lettering, and LaMa sees more of the
  surroundings and works at the page's own resolution, so screentones and thin lines stay sharp.

### Smaller exports
- Export CBZ and Export PDF first ask for the page quality (Original, High, Balanced, Small), a
  page width limit (for example 1600 px for phones) and whether black-and-white pages are stored in
  grayscale. Kazeru remembers the choice; Original exports as before. Only the exported file
  changes, never the project.
- A 43-page chapter of 1284 px PNG pages went from 96 MB as CBZ to 19 MB at Balanced and 12 MB at
  Small, 1200 px and grayscale, in about a second.
- PDF has its own list: Lossless (every pixel kept; the same chapter is 63 MB instead of 23 MB
  at the standard JPEG 90), Standard, Balanced and Small.
- A page is kept as it was when re-encoding would not make it smaller. The message after an export
  shows the new size next to the old one.
- **Enlarge small pages with AI**: the optional AI Upscaler (Real-ESRGAN anime, 3 MB) enlarges
  low-resolution pages up to the chosen width when exporting. Lines and lettering come out sharper;
  screentone dots turn into flat gray. It takes a few seconds per page (about 6 s for a 640 px page
  here), and the status bar shows the progress with a Cancel button.

### Editor
- Detect is one click with Kazeru Fast or Accurate and finds bubbles and free text together; the
  separate bubble and free-text choices remain for Kazeru Old. The Editor uses the model chosen in
  the Translate panel.
- Retranslating with a model that cannot read images asks to download Local OCR first.
- The **Review** tab next to Layers and Navigator lists the boxes across the chapter that need a
  look: text that does not fit, lettering that was not erased, empty boxes and boxes outside the
  page, and the boxes marked SKIP (turn Skipped off to hide those). Click one, or press F8 and
  Shift+F8, to go to it.
- **Batch edit** can be limited to bubbles, text outside bubbles, the selected boxes, boxes that
  contain the Find text, or bubbles of one drawn shape. Whole word keeps "Kak" from changing
  "Kakek". "Same as the selected box" copies one box's look to the others, each keeping its own
  bubble and rotation. The dialog counts the changes on this page and the other pages before
  running, and **Undo batch** puts the whole chapter back at once. Its Size sets a scale, one size
  in pixels for every box, or Auto.
- The text size can be read and typed in pixels as well as as a scale: Auto shows the size it
  draws at ("Auto · 22 px"), and the inspector's size field switches between × and px.

### Fixes
- An em dash or en dash in a translation no longer shows up as an empty box: the bundled fonts
  have no such glyph, so Kazeru draws a matching bar or hyphen instead.
- Cancel stops a translation at once, also in the middle of a request: the request is dropped
  (a model server on this computer stops working on it too) and the pages being translated are
  not written. Pages already finished are kept.
- Models on this computer (llama.cpp, Ollama, LM Studio at a `localhost` address with the
  Custom provider) get one request at a time, a cap on the answer length, and no time limit on
  the answer; when the server is not running, the run says so at once instead of retrying.
  Bubbles read with local OCR go in fewer requests.
- File, folder and save dialogs no longer freeze the window (for example under Wayland).
- Projects, the Editor's page strip and Translate no longer stutter while covers and page
  thumbnails load: large pages are decoded in the background.
- A model's answer can only fill boxes of the request it belongs to; an answer under the wrong
  number no longer lands in another bubble.
- Very large bubbles are sent in small groups and are upscaled less.

### Upgrading
- Settings, licence and projects are kept. If you used the old detector and it is not on this
  computer, Kazeru switches to Kazeru Fast; download Kazeru Old in Settings > Models to keep using it.
- Translating sound effects is turned off once with this update (it was on by default). Turn it
  back on in the Translate panel if you want it.

### Command line and agents
- `kzrs translate` takes `--detector` (`textseg-small`, `textseg-large`, `classic`) and
  `--read-mode` (`auto`, `vision`, `ocr`).
- `kzrs detect` uses Kazeru Fast by default and prints `{"bubbles": [...], "free_text": [...]}`;
  `--detector classic` prints the old list of boxes.
- `kzrs models` downloads `textseg-large`, `yolo`, `ocr`, `lama` and `upscale`.
- The agent tools `detect_bubbles`, `ocr_free_text` and `translate_page` (with `from_scratch`)
  take an optional `detector`.
- `kzrs export` takes `--quality` (100 is lossless), `--max-width` and `--grayscale` (`--jpeg-quality` still
  works), `--enlarge` for the AI Upscaler (`kzrs models upscale`), and so does the agent tool
  `export` (`quality`, `max_width`, `grayscale`, `enlarge`).

## 1.2.0 (2026-11-29)

### Kazeru
- KZRS is now called Kazeru. The window title, top bar, onboarding, update and licence messages,
  the command line help and the app names on Windows, Linux and macOS say Kazeru. There is a new
  icon (a cream "kz" with an amber ".ru" tag) and an amber accent. Installing over 1.1.x keeps
  your settings, licence and projects.
- Not renamed: the `kzrs` command, the data folders, licence codes (`KZRS-...`) and the names of
  the download files.
- "Supporter" is now called Pro in the app. Existing licence codes work as before.
- The Windows installer removes the old KZRS shortcuts when it upgrades in place.
- The update check looks at the new Kazeru release page first and then at the old one, so
  updates keep arriving while the pages move.

### macOS
- Kazeru for macOS: `KZRS-1.2.0-macos-arm64.dmg` for Apple Silicon Macs (M1 to M5) with macOS 13.4
  or newer. The app is Kazeru.app; shortcuts and tips show Cmd and Option.

### Buying Pro on the website
- A Pro code is bought and renewed on the website (kazeru.kouzen.my.id). In the app, "Buy on the
  website" opens the page; copy the code there, paste it under Have a code and press Activate.
  Codes you already have keep working, and an unfinished saved order still resumes.
- The renew button and the message for an ended licence say to renew on the website. The code
  stays the same and its end date moves on.

### Text effects
- Effects for lettering: a second outline, a drop shadow and an outer glow, sized in em. The
  Effects section of the inspector has one-click looks with an "Aa" preview, and Adjust for exact
  values.
- Shout gets a second outline; sound effects get a second outline and a hard shadow.
- The agent style tools read and set the effects. Boxes without effects draw as before, and old
  projects load unchanged.

### A calmer interface
- Editor, Reader and Projects share one start screen when nothing is open: an icon, a line of
  text, one main button and equal buttons under it. With nothing open the editor hides its tool
  rail and panels, and the status bar drops the old zoom and size.
- Dialogs dim the window behind them and have one close button. The status bar shows only when it
  has something to say.
- Projects: a placeholder cover for a missing folder (sorted last) and a Remove missing button.
  Recent skips chapters whose folder is gone.
- Settings marks the selected section with an accent line instead of a solid block. The mode tab
  line glides between tabs, and a page change is a short fade.
- The AI card opens a provider and model picker with a model list loader. The empty Glossary
  explains how learned names become terms.
- The second outline's "Text color" chip shows the text colour, not a crossed swatch.

## 1.1.0 (2026-11-22)

### macOS
- KZRS for macOS: `KZRS-1.1.0-macos-arm64.dmg` for Apple Silicon Macs (M1 to M5) with macOS 13.4
  or newer, added to this release on 2026-11-24. Shortcuts use Cmd and Option, and the menus and
  tips show them that way; Ctrl+Cmd+F switches the Reader to fullscreen.

### Speech bubbles and formatting
- Drawn speech bubbles under a box's text: Box, Rounded, Oval, Thought or Shout, with fill,
  outline, padding and a tail you aim with its own handle. They cover lettering that is hard to
  erase. The Bubble tool (U) puts one under a box, or makes a new box with one.
- Format part of a line: bold, italic, text colour, outline, font and size, from a toolbar over
  the Translation field (or tags such as `<b>`, `<c=red>`, `<s=150%>` typed in the text). The
  field shows the tags small and dim. The old `**bold**` and `*italic*` still work.
- The format menus open beside the panel, so the text and its selection stay in view.

### Your own fonts
- Add font... at the end of every font list (options bar, format toolbar, batch edit) imports TTF,
  OTF, TTC/OTC (every font in it), WOFF, or a ZIP of them. ZIPs are searched through all their
  folders, ZIPs inside ZIPs included, so a font bundle comes in at once; other files are left out.
- Imported fonts are kept by KZRS, named from the font itself ("Anime Ace Bold"), listed with a
  preview in their own lettering, and work in `<f=...>` tags. A font already there is not added
  twice; right-click one of your fonts in a list to remove it.
- Opening a page that names a font this computer does not have says so; it draws in Default.

### Editing faster
- Pages renamed in a file manager keep their edits: opening the chapter (or renaming while it
  is open) matches each page to its new file, so the editor no longer shows a black or wrong
  page and saving no longer writes the old name again (a duplicate page). A page whose file is
  gone shows its clean page in the Pages panel.
- Restore original: right-click a box (or several) to bring back the original page under them
  and remove those boxes, or empty page space to restore the whole page and remove all its text.
  One step, undone with Ctrl+Z.
- Deleted pages: Ctrl+Z right after Delete page puts the page back; later, the trash button in
  the Pages panel (or Deleted pages in a page's menu) lists them to restore, or empties the trash.
- Close (Ctrl+W, File menu, or the X in the Pages panel and the Reader bar) closes the chapter
  and shows the start screen.
- New project takes a PDF, CBZ, ZIP, EPUB or folder as well as images (one project per book or
  folder). Open project folder starts in the output folder instead of the home folder.
- `.kzrs` project files: Export as .kzrs project (Projects menu or File) packs the pages and their
  edit data into one file; File > Open, Open .kzrs file in Projects, dropping it on Projects or
  Open with KZRS unpacks it beside the chapters of its language and opens it in the editor.
- File menu: Translate pages, New project, Open (a .kzrs project, a book or an image)
  and Open folder (a project opens in the editor, other pages in the Reader). Projects explains
  its buttons, and Open project folder on a plain image folder starts a new project.
- CBZ and PDF exports of a project take only its pages, not copies or extra images in the folder;
  a failed CBZ export leaves no half-written file.
- File names work the same on Windows, macOS and Linux: images in ZIP and CBZ files with
  characters Windows forbids are unpacked with "_", and renaming a page to a different case
  works on Windows and macOS.
- Rename or delete a page from its right-click menu in the Pages panel (a duplicate page, a
  wrong name). The page's file and its edit data change together; a deleted page goes to the
  chapter's `.kzrs/trash/` folder, so it can still be put back.
- Select by rectangle: Ctrl+drag over the page selects every box and picture the rectangle
  touches; Shift+drag on empty page adds them to what is already selected.
- Translate area (A): drag over lettering and it becomes a box with its translation. Dragged over
  a box that is already there, it replaces that box and keeps its style instead of adding a
  second translation.
- Proofread by keyboard: Enter types over the selected box's text; while typing, Tab goes to the
  next box's text and on to the next page, Shift+Tab back.
- F4 repeats the last style change (colour, size, bubble...) on the selected boxes.
- Translate with a note (right-click a box): the AI translates it again following a short
  instruction such as "more casual" or "keep the name Kei"; recent notes are offered again.
- Continue: the empty editor (and Ctrl+K) opens the chapter and page you last edited.
- Edit a chapter while it is still translating: Edit opens the pages done so far; the others
  join the page list as they finish.
- Page Up / Page Down open the next page almost at once: the pages next to the open one are
  prepared ahead.
- The AI models used for erasing and finding bubbles load in the background when a chapter
  opens, so the first erase stroke does not wait for them. On a small computer (under 7 GB of
  memory or under 4 processor threads) they load when first used instead; Settings > Editor
  shows which way it works.
- Boxes you translate by hand are never skipped.

### Brush
- The Brush paints on its own layer under the text. Its new eraser takes off only what you
  painted, and the page shows again as it was, also after reopening the project. Clear paint
  removes all paint on the page. Paint made with earlier versions stays part of the page.
- Opacity (5 to 100%) replaces hardness: how much one stroke covers, or with the eraser how much
  paint comes off.

### Editor layout
- The inspector starts with an action bar (Translate, Erase, Find, Reset, Delete) and shows its
  settings as compact icon fields; the Layers list sits right under them.
- Tidier right-click menus with icons and shortcuts: one for a box, a picture, the page, and
  one for several selected items at once. Ctrl+A selects every box and picture.
- Tool rail in groups (select, paint, erase, lettering, pictures); the colour picker moved to
  the Brush options bar (I still picks).
- The page list numbers the pages and shows how many there are.
- Clearer icons, and "1 box" instead of "1 boxes".

### Reader, interface and translating
- Open PDF, CBZ, ZIP and EPUB files with KZRS from your file manager (Open with); they open in
  the Reader. KZRS is added as a choice, not made the default app. Also "Open book..." in the
  Reader and "Read a book" in the menu.
- Interface size: automatic on large screens (4K and 1440p at 100% scaling get a bigger
  interface), or pick 80 to 200% in Settings; Ctrl+Alt + / - / 0 change it.
- The page grid of a running translation marks every page being worked on (six at a time),
  not only the first.
- PDF export: pages of mixed resolution come out the same width.
- The Ctrl+K search no longer turns the screen dark over itself.

## 1.0.5 (2026-11-18)

### Buying a Supporter code
- Buy a code right in the app (Supporter activation > Buy a code): pick a plan, enter your
  email, scan the QRIS shown with any bank or e-wallet app. Once paid, the code activates itself;
  no receipt to send. The 0.7% QRIS fee is added to the price.
- Renew from Supporter > Renew…: the code stays the same and its end date moves on.
- A clearer Supporter screen: what Supporter adds on the left, the plans as cards with their
  price per month, and when active the code, end date and days left.
- The same purchase on the website (Supporter page). Discord is the community and the place to
  ask for help; the old QRIS picture and the #license receipt step are gone.

### Speed and accuracy
- Bubble detection about three times faster: the detector ran three times on every page (once per
  confidence stage); it now runs once and its result is filtered three ways. Same bubbles found.
- The detector model is half the size (52 MB instead of 104 MB): weights stored at half precision,
  same bubbles found.
- Local OCR reads vertical Japanese and Chinese correctly ("おい 待てよ！" was read as one wrong
  character) and is about a third faster: crops are read near their size on the page.
- Narration captions such as "Meanwhile..." are translated instead of skipped as credits.
- Big sound effects outside bubbles (such as "ドドド" or "ゴゴゴ" on screentone) are found: free text
  is detected on the page as it is, instead of with the bubbles blanked out first.
- Local OCR: a text the model leaves out twice (usually a credit line) is kept as SKIP instead of
  being sent again as a picture, which cost up to four extra requests per line.
- Rate limits: the wait Gemini asks for (`retryDelay`) is honoured, and with a per-minute cap a
  429 waits for the full minute.
- CLI: `--params` rejects unknown keys instead of ignoring them.
- Model downloads (OCR, LaMa) continue where they stopped: a dropped connection is retried from
  the bytes already saved, and an interrupted download continues next time instead of starting over.

### Reading bubbles
- Read bubbles: Auto, Vision or Local OCR (Settings > Translate). Auto checks once whether the
  chosen model can read images (a tiny picture of a digit) and uses vision when it can; a model
  that cannot gets the bubbles as text read on this computer by the OCR models. A model that
  refuses an image during a run is switched to OCR for the next pages.
- Test connection also says whether the model reads images.
- The editor's Translate again follows the same choice; boxes OCR cannot read are named in the log.
- Text outside bubbles is read once: the text found while detecting it is sent as is, so the
  OCR read mode no longer reads those boxes a second time.
- Starred sound-effect labels such as *BONK* stay separate from the dialogue next to them, so
  they are no longer erased together with it.
- The OCR prompt is now identical to the Android app's (checked by the parity test).
- Translate sound effects is on by default in the app (turned on once for existing settings;
  switching it off again keeps it off).
- Learned names no longer pick up whole lines of dialogue the AI listed by mistake; such
  entries from earlier chapters are left out of the prompt.

### Supporter
- New 3-month plan (Rp 10.000) next to 1 year (Rp 20.000) and 3 years (Rp 50.000).
- Free use is now 5 translated pages and 3 manual pages a day (was 10 and 5).
- The top bar chip shows the days left in the last 14 days of a plan, and the Supporter screen
  and Settings say how to renew (same code).

## 1.0.1 (2026-11-11)

### Faster translation
- About three times faster on a typical chapter: up to 3 requests go to the AI at once
  (Settings > AI provider > At once, 1 to 8), a translated batch is cleaned and lettered, three
  pages at a time, while the next one waits for the AI, and the batch after that is detected
  meanwhile.
- Bubbles the AI deliberately skips (credits, watermarks, name tags) are no longer sent again.
- Optional light model: small bubbles and short lines can go to a cheaper model of the same
  provider (Settings > AI provider > Light model); the main model takes anything it misses.
  It saves on an expensive main model; it does not make a chapter faster.
- Fewer "too many requests" errors on free API plans: KZRS sends at most 12 requests a minute
  to Google Gemini (its free plan allows about 15) and waits when it gets there. A dialog says
  why a chapter is waiting and lets you turn the limit off; set it for any provider in
  Settings > AI provider > Per minute.
- Retry failed pages: when a few pages fail (a rate limit, a timeout), one click sends only those
  again and keeps the pages already done.

### Consistent names
- The AI now reports the character names, places and terms it meets. Names a series keeps using
  (seen in 2 of its chapters) are spelled the same way in its next chapters. They are listed in
  the Glossary, where you can keep them as glossary terms or forget them.
  Turn it off in Settings > Prompt > Learn character names.

### A new look
- One menu button, a grouped Translate panel, recent projects with covers and hover actions.
- Translation progress shown on the pages themselves, skeleton thumbnails while they load,
  toasts for finished work and errors, softer dialogs.
- Find anything with Ctrl+K: modes, actions and projects.
- Accent colors (Amber, Blue, Violet, Green, Rose) in Settings > General.
- The editor's tools are grouped with richer tooltips, the inspector is aligned, and the zoom
  sits in a floating pill on the page.
- The app icon's ".rs" tag is amber, like the app.

### First start
- A three-step welcome: target language, AI provider (with a connection test, and the base URL
  and model for a custom server), then your first pages.
- Google Gemini is the default provider for new installs.

### Updates
- KZRS checks GitHub once a day for a newer version and says so; Help > Check for updates
  asks right away.

## 1.0.0 (2026-11-06)

First public release, for Windows and Linux. macOS is coming soon.

### Translate
- Translate images, folders, ZIP / CBZ, EPUB and PDF; each run becomes a project you can reopen.
- Bubble and free-text detection, OCR, inpainting and typesetting run on your computer; only the text
  goes to the translation provider.
- Providers: Google Gemini, Anthropic Claude, OpenAI, OpenRouter, Zen, OpenCode Go and any
  OpenAI-compatible endpoint (Ollama, LM Studio, vLLM...). Glossary and prompt options.
- LaMa (optional download) or fast Telea inpainting; five bundled comic fonts or your own.

### Editor
- Move, resize, rotate and restyle text boxes; oval boxes; multi-select, copy and paste.
- Style presets (Dialogue, Shout, Thought, Narration, SFX and your own), inline bold and italic,
  letter case, line and letter spacing.
- Brush, restore and erase tools, Erase area, pictures and layers, batch edit, undo and redo per page.
- The mouse wheel over a number field or slider changes it a step per notch.

### Reader and export
- Page and webtoon reading; export to CBZ or PDF.

### Free and Supporter
- Free: 10 translated pages and 5 manual (editor-only) pages a day; editing, reading and exporting
  what you already have are not limited.
- Supporter: no daily limits, plus the command line and the AI agent tools (MCP) for Claude Code,
  OpenCode and Codex. One code, one computer, 1 year or 3 years.

### Downloads
- Windows setup `.exe` (no admin needed) and `.msi`, Linux AppImage and `.tar.gz` (Ubuntu 24.04,
  Debian 13, Fedora 39, Mint 22 or newer).
- macOS `.dmg` (Apple Silicon): coming soon.
