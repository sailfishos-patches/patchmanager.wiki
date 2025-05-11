# Introduction

Do mind the definitions in [the glossary on the "Terms and wording"](https://github.com/sailfishos-patches/patchmanager/wiki/Terms-and-wording) wiki page.  These comprehensive definitions (in English) might also be helpful to properly determine the corresponding terms in other languages.

Please use the discussion thread ["Problematic source strings for translation"](https://github.com/sailfishos-patches/patchmanager/discussions/157) for feedback and criticism with regard to source strings (in English) and the aforementioned glossary.

# Translating Patches

### Creating multilingual Patches

Add appropriate `import` statement to your Patch:

`import org.SfietKonstantin.patchmanager 2.0`

Add property `pmTranslationLoaded` to the root object of your Patch:

`property bool pmTranslationLoaded: PatchManagerTranslator ? PatchManagerTranslator.installTranslator("name-of-your-patch") : false`

~~Change most visible text to~~ [ToDo: Understand & describe, what this is about, e.g. "Emit different text, when a translation was successfully loaded"?]:

`pmTranslationLoaded ? qsTr("Normal text if all is okay") : "Please update patchmanager!"`

#### Original sources
* [openrepos.net/content/coderus/patchmanager-30 (Internet Archive snapshot 2021-01-12)](https://web.archive.org/web/20220120051059/https://openrepos.net/content/coderus/patchmanager-30) now at [openrepos.net/content/patchmanager/patchmanager-legacy](https://openrepos.net/content/patchmanager/patchmanager-legacy)
* [coderus.openrepos.net/pm2/usage](https://coderus.openrepos.net/pm2/usage/)


# Translating Patchmanager

Do read and optionally follow the links of [the resolution of issue #27](https://github.com/sailfishos-patches/patchmanager/issues/27#issuecomment-1004491282).<br />
<sub>A suggestion [in a new issue](https://github.com/sailfishos-patches/patchmanager/issues) for a paragraph which integrates this information here will be highly appreciated.</sub>

## Qt utilities

### Qt Linguist
https://doc.qt.io/qt-5/linguist-manager.html

#### lupdate
https://linux.die.net/man/1/lupdate

The specific command for updating Patchmanager's translation source TS file from the source strings proper is ([all translatable source strings are beneath the `src` directory](https://github.com/search?q=repo%3Asailfishos-patches%2Fpatchmanager%20qsTranslate%28&type=code)):
`lupdate src -ts translations/settings-patchmanager.ts`<br />
<sub>Note that on e.g. OpenSUSE, installing Qt5 Linguist does not add `/usr/lib64/qt5/bin` to the search path, hence one has to use:
`/usr/lib64/qt5/bin/lupdate [-no-obsolete] src -ts translations/settings-patchmanager.ts`</sub>

#### lrelease
https://linux.die.net/man/1/lrelease


## Transifex

https://app.transifex.com/

https://app.transifex.com/coderus/patchmanager3/

https://app.transifex.com/coderus/patchmanager3/languages/

https://app.transifex.com/coderus/patchmanager3/content/