# Documentation

https://flight-manual.atom.io/getting-started/

---

# Installing Atom on a Windows

Download Atom for the Windows at https://atom.io/.

---

# Recommended Atom Packages

Install the following Atom packages.  Start Atom and select **Edit > Preferences > Install**.

## General

* highlight-line
* pretty-json
* sort-lines
* split-diff

## Builds

* language-docker
* language-jenkinsfile

## GitHub

* github -- May be already installed.  Enable this package if not already enabled.

## Markdown

* language-markdown
* [markdown-preview](https://github.com/atom/markdown-preview) -- May be already installed.
* [markdown-writer](https://atom.io/packages/markdown-writer)

To enable spell checking in markdown files:

* In Atom go to **Preferences > Packages > spell-check > Settings**.
* In **Grammars**, add `text.md`.

## UI

* language-babel
* pigments

---

# Atom Git Integration

* Set the location of the cloned git repos.
    * Open **Preferences** to show the **Settings** tab and select **Core**.
    * Scroll down to the **Project Home** section.
    * Enter the location of the cloned git repos.  On a RHEL dev VM, this is `/home/ibmadmin/git`.
    * Close the **Settings** tab.
* Open git repo with **File > Add Project Folder**.  Select the git repo folder -- for example `~/git/xyz`.
* Show the Git tab with **Packages > GitHub > Toggle Git Tab**.
    * From the Git tab, you can manage the staged changes, commit, fetch, pull, create a branch, switch to an existing local branch.
    * To delete a local branch, enter the [git commands to delete a local branch](https://github.ibm.com/fci/wiki/wiki/Git-Command-Line#deleting-a-local-branch).

---

### Useful packages for Atom IDE:
To install Atom packages go to: edit > preferences > install and search for the package you want to install.

| Package | Purpose |
| --- | --- |
| atom-beautify | Makes the code formatted beautifully and keeps it consistant |
| autocomplete-modules | Autocomplete for require/import statements |
| file-icons | Adds file icons |
| highlight-selected | Highlights occurrences of selected word |
| language-babel | Language grammar for JavaScript ES201x, React JSX, Flow and GraphQL Grammar |
| pigments | Color codes show directly in the code |
| linter | A base linter (syntax checker) |
| linter-eslint | Lint JavaScript on the fly (our project adds Babel support) |
| platformio-ide-terminal | Terminal(s) inside Atom |