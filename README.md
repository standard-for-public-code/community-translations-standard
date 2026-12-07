# Translations of the Standard for Public Code
<!-- SPDX-License-Identifier: CC0-1.0 -->
<!-- SPDX-FileCopyrightText: 2025-2026 Standard for Public Code Authors, https://www.standardforpubliccode.org/AUTHORS; 2021-2024 The Foundation for Public Code <info@publiccode.net>, https://www.standardforpubliccode.org/AUTHORS -->

This is a repository for translations of the [Standard for Public Code](https://www.standardforpubliccode.org/).
The Dutch translation in [nl](nl/index.md) is maintained in the [Code for NL fork](https://github.com/codefornl/community-translations-standard) and regularly synced to this repository.

[![pages-build-deployment](https://github.com/standard-for-public-code/community-translations-standard/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/standard-for-public-code/community-translations-standard/actions/workflows/pages/pages-build-deployment)

## Contribute

The Standard for Public Code is [community governed](https://github.com/standard-for-public-code/standard-for-public-code/blob/develop/GOVERNANCE.md).

Join our [community calls](https://community.standardforpubliccode.org/), come say hello on our [discussion board](https://github.com/standard-for-public-code/standard-for-public-code/discussions), or feel free to leave an issue on any of [our repositories](https://github.com/orgs/standard-for-public-code/repositories).

Anyone may start a translation of the standard.

Please place your translation in a folder named with an [RFC 5646](https://www.rfc-editor.org/info/rfc5646) language code (for example `es` for Spanish or `da` for Danish or `zh_Hant_TW` for Chinese with traditional script for the Taiwan locale).

In order for our scripts that generate PDFs to work as easily as possible, do not translate file names, folder names or the front matter.

You may use `script/new-translation.sh` to get started.

This script copies the English files into the translation folder that you specify.

In the pull request, also remember to update the table in [index.md](index.md) with a link to the translation and which version this is a translation of.
Translations are listed in alphabetical order.

### Files to translate

These are the files that need to be translated before it is ready for review.

- [index.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/index.md)
- all files in the folder [criteria](https://github.com/standard-for-public-code/standard-for-public-code/tree/main/criteria) except for _template.md
- [readers-guide.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/readers-guide.md)
- [glossary.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/glossary.md)
- [CODE_OF_CONDUCT.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/CODE_OF_CONDUCT.md)
- [CONTRIBUTING.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/CONTRIBUTING.md)
- [GOVERNANCE.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/GOVERNANCE.md)
- [CHANGELOG.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/CHANGELOG.md)
- [AUTHORS.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/AUTHORS.md)
- [standard-print.html](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/standard-print.html)
- [print-cover.html](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/print-cover.html)

While standard-print.html and print-cover.html are large files, the only text that needs to be translated are the ones in the table below (some in two places in the file).

| English text |
|-|
| Request for contributions |
| Standard for Public Code |
| Table of Contents |
| Authors |
| Readers guide |
| Glossary |
| Criteria |
| Contributing guide |
| Code of conduct |
| Governance |
| Version history |
| License |
| Contact |
| This license is the legal contract that allows anyone to do anything they like with the content in this entire document. |
| The Standard for Public Code supports the collaborative creation of codebases that are usable, open, legible, accountable, accessible and sustainable. |
| The Standard includes guidance to policymakers, managers, designers and developers creating and managing codebases. |
| The standard specifies the criteria: |
| Request for contributions |
| What public code is and how to implement it for: |
| Public policy makers |
| Managers |
| Developers and designers |
| Draft |
| Version |

The license does not need to be translated since that is copied from another project.
If there is a translation available in the target language for it, it *may* be included.

If a translation of the license is not available yet, but you really need it, we encourage you to translate it upstream.
That way it will benefit more people and you can get help from a community that knows the license well.

#### Foreword

The [foreword.md](https://github.com/standard-for-public-code/standard-for-public-code/blob/main/foreword.md) gives context about the concept of Public Code.
The foreword may be translated or even customized for a locale's context.

### Review of a translation

Before we merge a pull request for a new or updated translation it must be reviewed.
This should be done by a native speaker coming from a different context than the person submitting the pull request.

## Problems, suggestions and questions in issues


You can report problems, suggest changes or ask questions by [creating a GitHub issue](https://help.github.com/articles/creating-an-issue/) for this project in the [GitHub Issues for community translations](https://github.com/standard-for-public-code/community-translations-standard/issues).

Or [join the next community call](https://community.standardforpubliccode.org/) to give feedback.

## Preview, build and deploy

Use `./script/serve.sh` to serve.

Use `./script/pdf.sh` to generate pdf.

The partner logos on the Dutch print cover are trademarks and therefore not included in this repository.
To print with logos, place `BZK-logo.png` and `Developer-Overheid-logo.png` in `nl/assets/logos/` before generating the PDF.

For this, `bundle exec jekyll` needs to work, so `bundler` and `jekyll` need to be installed.

Also some other software is needed. Please check out https://github.com/standard-for-public-code/standard-for-public-code/blob/develop/docs/printing.md for instructions.

## Code of Conduct

This repository uses a [code of conduct](CODE_OF_CONDUCT.md), please respect it.

## License

All translations must be submitted under [CC0 1.0](LICENSE).
