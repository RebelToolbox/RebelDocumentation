# Rebel Toolbox Translations

This folder contains the Rebel Toolbox documentation translation files.

If you want to contribute to any of the Rebel Toolbox translations,
please use our [Weblate](https://hosted.weblate.org/engage/rebel-toolbox/) project.

The Rebel Toolbox translation files are updated automatically and synced with Weblate.
The Rebel Toolbox translation file updates are made using [Make](https://www.gnu.org/software/make/manual/make.html) files.
The translation file updates and Weblate syncs are run on a schedule using a GitHub [workflow](https://github.com/RebelToolbox/RebelDocumentation/blob/main/.github/workflows/update-translations.yaml).
The GitHub workflow creates Pull Requests that trigger build tests.
Assuming the build tests pass, the changes are merged.

The Rebel Toolbox translation updates are divided into two parts:
- **Rebel Engine API translations:** Found in the [`api/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/_translations/api) folder.
- **Rebel Documentation translations:** Found in the [`docs/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/_translations/docs) folder.

## Rebel Engine API translations

The Rebel Engine API translations are stored in the [`api/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/_translations/api) folder.
The `api/` folder contains a separate folder for each supported Rebel Engine API translation.
The folder name is the [language code used by Weblate](https://docs.weblate.org/en/latest/admin/languages.html#language-code).

The Rebel Engine API documentation and its translations are maintained in the [Rebel Engine](https://github.com/RebelToolbox/RebelEngine/) repository.
The documentation files are stored there in the [`docs/`](https://github.com/RebelToolbox/RebelEngine/tree/main/docs) folder in XML files.
The translation files are stored there in the [`translations/`](https://github.com/RebelToolbox/RebelEngine/tree/main/translations) folder.
The XML files are converted to [reStructuredText](https://docutils.sourceforge.io/rst.html) (reST) and stored in the [`api/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/_translations/api) folder here.
The XML files are converted to reST files using our [`rst_from_xml.py`](https://github.com/RebelToolbox/RebelEngine/blob/main/tools/scripts/rst_from_xml.py) script.

When a Rebel Engine API translation reaches a level of completion (currently 90%),
it is added to the supported Rebel Engine API translations.
To add a supported Rebel Engine API translation, we add a folder with the name of the language code.
The next time the [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/api/Makefile)'s `update-translations` recipe is run, the new translation will be created.

The [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/api/Makefile) depends on a build of Rebel Editor that contains the current Rebel Engine API translations.
The [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/api/Makefile) expects to find the executable `RebelEngine/bin/rebel.linux.tools.64` in the Rebel Documentation root folder.
The best way to achieve this is to clone the [Rebel Engine](https://github.com/RebelToolbox/RebelEngine/) repository into the root of Rebel Documentation.
The [`.gitignore`](https://github.com/RebelToolbox/RebelDocumentation/blob/main/.gitignore) file has been updated to ignore this `RebelEngine/` folder.
Alternatively, the [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/api/Makefile)'s `update-translations` recipe can be run with the `REBEL_ENGINE_ROOT` and `REBEL_EXECUTABLE` options set.
The `REBEL_ENGINE_ROOT` option specifies the location of the Rebel Engine root folder.
The `REBEL_EXECUTABLE` option specifies the Rebel Engine binary file with the location relative to the `REBEL_ENGINE_ROOT` folder.

As with the Rebel Engine API documentation,
the Rebel Engine API translations are automatically generated from Rebel Engine's [XML docs](https://github.com/RebelToolbox/RebelEngine/tree/main/docs).
For each language code folder found in the [`api/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/_translations/api) folder,
the [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/api/Makefile) will run Rebel Editor with the `--generate-docs -l <LANGUAGE_CODE>` options.
This converts the XML files to translated XML files.
The [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/api/Makefile) will then use our [`rst_from_xml.py`](https://github.com/RebelToolbox/RebelEngine/blob/main/tools/scripts/rst_from_xml.py) script to convert the translated XML files to translated reST files.
The translated reST files are saved in the `api/<LANGUAGE_CODE>` folder.
Finally, the changes made to the Rebel Engine XML files are reset back to the original English.

## Rebel Documentation translations

The Rebel Documentation translation updates are managed in three stages:
- Rebel Documentation template updates
- Rebel Documentation string updates
- Rebel Documentation locale updates

### Rebel Documentation translation templates

The Rebel Documentation is written in English using [reStructuredText](https://docutils.sourceforge.io/rst.html) (reST) files.
The [Sphinx](https://www.sphinx-doc.org/en/master/usage/advanced/intl.html#sphinx-internationalization-details) [`gettext`](https://www.gnu.org/software/gettext/manual/gettext.html) build tool is used to extract the text strings into `.pot` (Portable Object Template) files.
Each section (folder in the Rebel Documentation root directory) has its own `.pot` file.
These `.pot` files, except for the `api.pot` file, are merged into the [`docs/docs.pot`](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/docs/docs.pot) file
using [`msgcat`](https://www.gnu.org/software/gettext/manual/html_node/msgcat-Invocation.html).
The `api.pot` file is excluded, because the Rebel Engine API is translated separately.
See the [Rebel Engine API translations](#rebel-engine-api-translations) section above for more information.
The [`docs/docs.pot`](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/docs/docs.pot) file contains all the Rebel Documentation text strings.

### Rebel Documentation strings and Portable Object files

Each language has its own translation file; its `.po` ([Portable Object](https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html)) file.
The `.po` filename is the [language code used by Weblate](https://docs.weblate.org/en/latest/admin/languages.html#language-code).
These language translation `.po` files are stored in the [`docs`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/_translations/docs) folder.

The Rebel Documentation translations depend on the [`docs/docs.pot`](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/docs/docs.pot) translation template file created [above](#rebel-documentation-translation-templates).
Updates to the [`docs/docs.pot`](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/docs/docs.pot) file's text strings are merged into each language's translation `.po` file
using [`msgmerge`](https://www.gnu.org/software/gettext/manual/html_node/msgmerge-Invocation.html).

The [`docs/docs.pot`](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/docs/docs.pot) file and all the `.po` files in the [`docs/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/_translations/docs) folder are synced with our [Weblate project](https://hosted.weblate.org/projects/rebel-toolbox/)'s [Rebel Documentation component](https://hosted.weblate.org/projects/rebel-toolbox/rebel-documentation/).
All updates to the translations are done on Weblate by the Weblate community.
Commits on Weblate are then synced with the `.po` files here.

If your language is not yet available, you can [add a new language](https://hosted.weblate.org/new-lang/rebel-toolbox/rebel-documentation/) to the [Rebel Documentation component](https://hosted.weblate.org/projects/rebel-toolbox/rebel-documentation/).
For more information on Weblate and contributing to translations visit our [Weblate project](https://hosted.weblate.org/engage/rebel-toolbox/).

### Rebel Documentation locales

The Rebel Documentation root folder contains the [`locales/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/locales/) folder.
The `locales/` folder contains a separate folder for each supported Rebel Documentation translation.
The folder name is the [language code used by Weblate](https://docs.weblate.org/en/latest/admin/languages.html#language-code).
Inside each `locales/<LANGUAGE_CODE>/` folder is a `LC_MESSAGES` folder.
Inside each `locales/<LANGUAGE_CODE>/LC_MESSAGES` folder are the language's `.po` ([Portable Object](https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html)) files.
Each section (except the Rebel Engine API) has its own `.po` file.

When a Rebel Documentation translation reaches a level of completion (currently 90%),
it is added to the supported Rebel Documentation translations.
To add a supported Rebel Documentation translation, we add a folder with the name of the language code to the [`locales/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/locales/) folder.
The next time the [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/docs/Makefile)'s `update-translations` recipe is run, the new translation will be created.

The [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/_translations/docs/Makefile) depends on the Rebel Documentation section [templates](#rebel-documentation-translation-templates) and the language's [`.po` (Portable Object file)](#rebel-documentation-strings-and-portable-object-files) created above.
The language's `.po` file is merged with each section's `.pot` template file using [`msgmerge`](https://www.gnu.org/software/gettext/manual/html_node/msgmerge-Invocation.html).
Each section's `.po` file is saved in the language's `locales/<LANGUAGE_CODE>/LC_MESSAGES` folder.

## Building translated Rebel Toolbox Documentation

To build Rebel Toolbox Documentation for another language requires supported translations for both:
- [Rebel Engine API](#rebel-engine-api-translations) and
- [Rebel Documentation](#rebel-documentation-translations)

See the above sections for how we create supported versions for each part.

Once supported versions of both parts are available,
the language is added to the supported languages in the Sphinx configuration file.
In the `conf.py` file, section 3: Options for internationalization,
the supported language is added to the `supported_languages` dictionary.
The dictionary entry's key is the [language code used by Weblate](https://docs.weblate.org/en/latest/admin/languages.html#language-code).
The dictionary entry's value is the language's translation of "Rebel Toolbox (%s) documentation in English",
where (%s) will automatically be replaced with the current version number.

To build the html documentation for a supported language,
run `make html LANGUAGE_CODE=<LANGUAGE_CODE>`.
The [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/Makefile) will copy the supported Rebel Engine API translated language's reST files found in the `api/<LANGUAGE_CODE>` folder to the Rebel Documentation root directory [`api/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/api) folder.
The [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/Makefile) will use the supported Rebel Documentation translation `.po` files found in the `locales/<LANGUAGE_CODE>` folder in the Rebel Documentation root directory to translate the remaining reST files.
Once the build is complete the [Makefile](https://github.com/RebelToolbox/RebelDocumentation/blob/main/Makefile) will restore the original Rebel Documentation root [`api/`](https://github.com/RebelToolbox/RebelDocumentation/tree/main/api) directory.

## Publishing Rebel Toolbox Documentation translations

Rebel Toolbox Documentation is published at https://docs.rebeltoolbox.com and
hosted by [Read the Docs](https://readthedocs.org/).
When both a language's [Rebel Engine API](#rebel-engine-api-translations) and [Rebel Documentation](#rebel-documentation-translations) translations reach a level of completion (currently 90%), and
the translated [build](#building-translated-rebel-toolbox-documentation) succeeds without warnings or errors,
it is added to the supported Rebel Toolbox Documentation translations.
An entry is added to the `supported_languages` dictionary in the Rebel Documentation Sphinx' [`conf.py`](https://github.com/RebelToolbox/RebelDocumentation/blob/main/conf.py) file's "Options for internationalization" section.
A project for the language is added to Read the Docs and added as a subproject to the default English version.
Read the Docs will build the html files for each language subproject and make the translated
documentation available to all.
