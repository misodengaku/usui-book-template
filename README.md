# example


# build book

## Docker

```bash
$ make pdf
```

## native
```bash
$ sudo sh install-tools.sh
$ uv sync
$ uv run make latexpdfja
```

# start new project
```bash
$ uv run startproject 
==================================================
Book Template - Start Project
==================================================

Project name: example
Book title [example タイトル]: タイトル入力例
Author(s) [著者名]: user
Copyright year [2019]: 2026

Summary:
  Project name : example
  Safe name    : example
  Title        : 時報生成器の本
  Author(s)    : user
  Year         : 2026

Proceed? [Y/n]: y

  Updated /home/user/example/source/conf.py
  Updated /home/user/example/Makefile
  Updated /home/user/example/.github/workflows/pdf.yml
  Updated /home/user/example/pyproject.toml
  Updated /home/user/example/README.md
  Updated /home/user/example/source/00-maegaki.rst
  Updated /home/user/example/source/post.rst

Project initialized successfully!

Next steps:
  1. Edit source/conf.py to fine-tune PDF/LaTeX settings
  2. Replace the sample chapters in source/
  3. Update the cover/colophon images in illustrator/
  4. Add SVG images to source/images/ and reference them with ``.. figure::``
  5. Build: make pdf

SVG images
==========

SVG files placed under ``source/images/`` can be embedded directly as vector images in the PDF.

Example::

  .. figure:: images/sample.svg

      Caption text

This uses the LaTeX ``svg`` package with Inkscape. The Docker image
``misodengaku/tex`` includes ``texlive-pictures`` and ``inkscape``
so no local conversion step is required.

If you build without Docker, install Inkscape and a TeX Live that
includes ``texlive-pictures`` (``svg.sty``) on your system.
```