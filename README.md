![Version](https://img.shields.io/static/v1?label=neomacs-init-el&message=0.1.1&color=brightgreen)
![License: gpl-3.0](https://img.shields.io/badge/License-GPL%20v3-blue.svg)

# Initialization file for neoemacs (GNU Emacs 31 parallel) configured for writing research papers

I deploy James Cherti's [minimal-emacs](https://github.com/jamescherti/minimal-emacs.d) for [neomacs](https://github.com/eval-exec/neomacs).
There are two Neomacs versions. 
This version is written in Rust, has 46 developers, and is actively developed.
This project promises to stay active.

Neomacs is a rewrite of Emacs, replacing C and C++ with Rust.
This rewrite of Emacs promises to enable GPU and multithreading support.
Although this package is alpha, I find it stable enough for daily use.

This deployment includes my customizations and package configurations.
I am using this on a 2024 MacBook Pro with an M4 chip.
I spent several hours porting my Emacs32 configuration files to Neomacs.
I am posting these files to save others time.

# Speed of startup on Apple Silicon M4 chip


| Core | No. Packages | Startup Time (s)|
|------|-----|-----|
| GNU Emacs 32 | 317 | 19.38 |
| Neomacs 0.23 | 315 | 14.56 |


# Features of my configuration

My configuration supports the heavy use of these features to support writing academic papers, books, and slideshows:

- Speech-to-Text: Use Whisper for dictation into Emacs and for processing audio files from DVRs via the [whisper-dvr](https://github.com/MooersLab/whisper-dvr).
- org-mode for [writing project log files](https://github.com/MooersLab/writingLogTemplateInOrg) for tracking plans, decisions, correspondence, and progress on writing projects. Could be adapted to programming projects.
- LaTeX with org-mode-like functions for writing research papers. See [latex structure](https://github.com/MooersLab/latex-structure), [latex-tempo](https://github.com/MooersLab/latex-tempo), [latex speed commands](https://github.com/MooersLab/latex-speed-commands-el).
- [Pulldown menu](https://github.com/MooersLab/latex-index-pulldown-el) navigation of the sections of a LaTeX document.
- [Grammarly like frontend for the Language-Too](https://github.com/MooersLab/grammar-card-el) that making editing a joy.
- Use of my four-digit folder indexing system for project management. The numbers enable rapid navigation between folders and opening of writing log files and manuscript files.
- [autoslip-roam](): my implementation of folgezettels on top of org-roam. It automates backlink creation, thereby saving time and frustration with hyperlinks.
- citar for bibliographic management.
- org-ref for BibTeX and PDF retrieval, auto-renaming, and auto-filing. Copy the DOI to the clipboard and enter C-c C-g to retrieve the BibTeX entry; append it to global.bib, download the corresponding PDF, store it in the correct folder, and rename the PDF to the citekey.

In LaTeX buffers, the `C-c f` prefix folds and unfolds sections with my [latex-fold-subsections](https://github.com/MooersLab/latex-fold-subsection-el) package.



# Installing neomacs

I installed neomacs as follows with Homebrew:

```bash
brew install --cask neomacs-core/tap/neomacs
```

# Installing this configuration

The configuration expects to live in `~/minimal-neomacs.d` because `pre-early-init.el` sets that path.
Edit the path in `pre-early-init.el` if you prefer another folder.

```bash
git clone https://github.com/MooersLab/neomacs-minimal-init.git ~/minimal-neoemacs.d
```

Then start Emacs with the `nng` alias described below.
The first start takes several minutes because straight.el clones and builds many of the 315 packages.
Later starts are much faster; see the table above.

Git must be installed beforehand.
Several packages also call external programs, such as aspell, fswatch, and ltex-ls-plus.
You can install these programs with Homebrew or MacPorts.
A package whose program is missing reports this in the `*Messages*` or `*Warnings*` buffer.

# Files

I manually edited these files from [here](https://github.com/MooersLab/emacs32-minimal-init) to customize them for use with neomacs.

| File                           | Source               | Purpose                                                                    |
|--------------------------------|----------------------|----------------------------------------------------------------------------|
| `early-init.el`                | minimal-emacs.d      | Startup settings from the upstream project. Left unchanged.                |
| `init.el`                      | minimal-emacs.d      | Main settings from the upstream project. Left unchanged.                   |
| `pre-early-init.el`            | this repository      | Sets the configuration folder and moves generated files into `var/`.       |
| `post-early-init.el`           | this repository      | Sets the priority of the package archives.                                 |
| `pre-init.el`                  | this repository      | Bootstraps straight.el and silences two harmless warnings.                 |
| `post-init.el`                 | this repository      | My customizations and package configurations.                              |
| `private-post-init.el.example` | this repository      | Template for your own private settings. See the next section.              |

The upstream project loads the four `pre-` and `post-` files at fixed points during startup.
This layout lets me update `early-init.el` and `init.el` from upstream without touching my own settings.

# Keeping personal settings in a private file

Some settings need to be kept private.
Examples are packages that I am still developing and load from a local folder, paths to my own notes and data, and my e-mail address.
These settings do not belong in a shared file.
A reader would have to find them and comment them out before Emacs would start.

I keep such settings in a second file, `private-post-init.el`, that is not in this repository.
`post-init.el` loads this file when it is present and skips it when it is absent.
The loader sits after the message `Start loading user-made packages.` in `post-init.el`.

- When the file is absent, Emacs prints `No private-post-init.el found. Skipping private configuration.` and continues.
- When the file is present, Emacs prints `Loaded private-post-init.el.` after loading it.
- When the file contains an error, Emacs shows a warning and continues with the rest of `post-init.el`.

As a result, this configuration starts without any private file, and you do not need to comment out any of my lines.

## Using the example file

To add your own private settings, copy the example and edit the copy.

```bash
cp ~/minimal-emacs.d/private-post-init.el.example ~/minimal-emacs.d/private-post-init.el
```

Every form in the example is commented out, so the copy does nothing until you edit it.
The file has two sections.

| Section | When it runs                                                        | Use it for                                                                 |
|---------|---------------------------------------------------------------------|----------------------------------------------------------------------------|
| EARLY   | At the point where `post-init.el` loads the file.                   | Local packages and settings that do not depend on other packages.          |
| LATE    | From `after-init-hook`, after all of `post-init.el` has loaded.     | Code that needs packages configured later, such as transient or hydra.     |

Place a setting for a package that `post-init.el` configures inside `with-eval-after-load`.
The example shows this for ebib.

## Keeping the private file private

Do not add `private-post-init.el` to a public repository.
If you track your copy of this configuration with Git, add the file name to `.gitignore`.
I keep my own private file in a separate private repository.

# Paths that you will want to change

`post-init.el` still contains paths that point to folders on my computer.
None of them stops Emacs from starting, but the features that use them will not work until you change them.
Search `post-init.el` for these strings.

| Path                          | Used for                                              |
|-------------------------------|-------------------------------------------------------|
| `~/org`                       | Task files, project registry, and project logs.       |
| `~/org-roam`                  | The org-roam zettelkasten.                            |
| `~/globalbibtex/global.bib`   | The main BibTeX library.                              |
| `~/0papersLabeled`            | Article PDFs named by citekey.                        |
| `~/0booksLabeled`             | Book PDFs named by citekey.                           |
| `~/e30fewpackages`            | Snippets, tree-sitter grammars, and a word list from my earlier Emacs 30 setup. |


# Shell aliases

I have been using emacsclient to run Emacs for several days at a time.
I use the following aliases, sourced in a zsh shell on startup:

```bash
# Use of the GUI without the server
alias nmg='open -na /Applications/neomacs.app --args --init-directory ~/minimal-neomacs.d'

# Use of the terminal version of Emacs
alias nmt='open -na /Applications/neomacs.app --nw -args --init-directory ~/minimal-neomacs.d'
```

The `nmg` alias starts the GUI, and the `nmt` alias starts Emacs in the terminal.
On a Mac keyboard, the Option key serves as Meta in the terminal.
The configuration also supports using the Alt (or Command) key as Meta.


# Update history

| Version | Date       | Changes                                                                                                          |
|---------|------------|------------------------------------------------------------------------------------------------------------------|
| 0.1.0   | 2026-12-28 | First release.                                                                                                   |

# Sources of funding

- NIH: R01 CA242845
- NIH: R01 AI088011
- NIH: P30 CA225520 (PI: R. Mannel)
- NIH: P20 GM103640 and P30 GM145423 (PI: A. West)

# Author

Blaine Mooers, Department of Biochemistry and Physiology, University of Oklahoma Health Sciences Center, blaine-mooers@ou.edu.
