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




# Features

My configuration supports the heavy use of these features:

- Speech-to-Text: Use of Whisper for dictation into Emacs and for processing audio files from DVRs.
- org-mode for writing project log files for tracking plans, decisions, correspondence, and progress.
- LaTeX with org-mode-like functions for writing research papers.
- Use of my four-digit folder indexing system for project management. The numbers enable rapid navigation between folders and opening of writing log file and manuscript files.
- autoslip-roam: my implementation of folgezettels on top of org-roam. It automates backlink creation, thereby saving time.
- citar for bibliographic management.
- org-ref for BibTeX and PDF retrieval, auto-renaming, and auto-filing.

In LaTeX buffers, the `C-c f` prefix folds and unfolds sections with my [latex-fold-subsections](https://github.com/MooersLab/latex-fold-subsection-el) package.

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
