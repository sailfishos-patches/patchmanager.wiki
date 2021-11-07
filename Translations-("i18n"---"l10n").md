#### Creating multilingual Patches

Add appropriate `import` statement to your Patch:

`import org.SfietKonstantin.patchmanager 2.0`

Add property `pmTranslationLoaded` to the root object of your Patch:

`property bool pmTranslationLoaded: PatchManagerTranslator ? PatchManagerTranslator.installTranslator("name-of-your-patch") : false`

~~Change most visible text to~~ [ToDo: Understand & describe, what this is about, e.g. "Emit different text, when a translation was successfully loaded"?]:

`pmTranslationLoaded ? qsTr("Normal text if all is okay") : "Please update patchmanager!"`

Original source: https://openrepos.net/content/coderus/patchmanager-30