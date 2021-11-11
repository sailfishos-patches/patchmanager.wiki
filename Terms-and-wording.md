### A
* **activate** (a Patch)  To put a Patch into active use.  Its state term is simply "active", not "activated" (even though one can argue that these two terms have a slightly different meaning).  Note that older versions of Patchmanager used the term "~~apply~~" and its state term "~~applied~~" for this.  Also note that this is completely unrelated to "install".
* ~~**apply**~~ (a Patch)  Superseded by "activate", because its antonym ("counterterm") "~~unapply~~" and its state term "~~unapplied~~" are awkward and slightly problematic in English and seriously problematic on a couple of other languages.

### D
* **deactivate** (a Patch)  To put a Patch out of active use.  Its state term is simply "**in**active", not "deactivated" (even though one can argue that these two terms have a slightly different meaning).  Note that older versions of Patchmanager used the problematic term "~~unapply~~" and its state term "~~unapplied~~" for this.
* ~~**diff**~~  Ambiguous term, to be avoided, because using it without explicitly specifying what is meant regularly results in misunderstandings.  Usually it is to be interpreted as a colloquialism among UNIX geeks for the output of the `diff` command, either on the screen or in a "diff file", but may as well address the `diff` command or a diff file proper, depending on the context.
* **`diff`** [in monospaced font]  Denotes the `diff` command (UNIX utility).
* **diff file**  The output of the `diff` command redirected to a file.  It can be directly utilised by the `patch` utility to alter one or multiple, arbitrary files.

### I
* **inactive** (Patch)  A Patch, which is installed, but not in use.  Note that older versions of Patchmanager used the problematic term "~~unapplied~~" for this.
* **install** (a Patch)  Addresses the process of downloading and installing a Patch, after which it is locally deployed on the device but not yet active.

### P
* **Patch** [spelled with a capital "P"]  A patch bundle for Patchmanager, either from the Web Catalog or as an RPM.  It is *always* spelled with a capital "P", because it is a name, specifically conforming to this definition.  It always contains a single patch file and might contain additional files (metadata, icon etc.).
* **Patch RPM**  Explicitly denotes a Patch packaged as an RPM file in contrast to a Patch from the Web Catalog.  "Patch RPM" is a synonym for "RPM Patch".
* ~~**patch**~~  Ambiguous term, to be avoided, because using it without explicitly specifying what is meant regularly results in misunderstandings.  May address a Patch, the `patch` command or a patch file, depending on the context.
* **`patch`** [in monospaced font]  Denotes the `patch` command (UNIX utility).
* **patch file**  A file in the "unified diff format", which can be applied per the `patch` command.  Usually created by the `diff` command using the option switch `-u`.
* **Patchmanager**  The app for SailfishOS these pages are for and about.  It is always spelled with a capital "P", because it is a name.
* *Punctuation marks* [their usage and meaning]
  * Full sentences which include a verb must end with a full stop ("**.**").  It must be omitted for phrases which are not real sentences.
  * The exclamation mark ("**!**") shall solely be used to conclude full sentences, which indicate that something went wrong (denoting failures, errors etc.).  Do not use it for simply emphasising a statement.
  * The ellipsis character ("**…**") denotes that a new window, page or view will be opened.  Do not use it or its improper substitution by three full stop characters ("**. . .**") for indicating "continuing" or "wait a while".

### R
* **remove** (a Patch)  Deleting a Patch (i.e., all its locally deployed components) from a device. 
* **`rpm`** [in monospaced font]  Usually addresses the `rpm` command, but is sometimes ambiguously used to address the whole RPM utility.
* **RPM**  Should only be used for addressing the RPM (RedHat Package Manager) utility, which is comprised of multiple executable files, among them the `rpm` command.  But in practice "RPM" is very often used to denote an RPM file, aka RPM package.
* **RPM file**  An installable file bundle for the `rpm` (RedHat Package Manager) utility.  Usually used for distributing executable files, but may bundle any kind of files.  In the context of Patchmanager mostly used as a way to bundle a patch file with its associated files and to distribute the resulting "RPM Patch", as an alternative to the Web Catalog.
* **RPM package** Synonym for RPM file.
* **RPM Patch**  Explicitly denotes a Patch packaged as an RPM file in contrast to a Patch from the Web Catalog.  "RPM Patch" is a synonym for "Patch RPM".


### S
* **SailfishOS**  A Linux distribution aimed at mobile devices, created and maintained by Jolla.  At GitHub we use the original spelling without a space before the "OS", although since 2015 Jolla spells it "Sailfish OS", which requires a *non-breaking space* between the "Sailfish" and "OS".  This modern spelling is problematic, because a non-breaking space cannot be entered in Markdown (e.g., here in this wiki) and is tedious to enter in a word processor or HTML (as "Sailfish&nbspOS"), but without it a line or even page break may occur between the "Sailfish" and the "OS".
* **Sailversion**  A web page, which lists all available releases of SailfishOS at https://coderus.openrepos.net/whitesoft/sailversion

### U
* ~~**uninstall**~~ (a Patch)  Awkward IT-term, the proper term is "remove", which is also the term which superseded "~~uninstall~~" for Patchmanager.
* ~~**unapply**~~ (a Patch)  Superseded by "deactivate", because "~~unapply~~" and its state term "~~unapplied~~" are awkward and slightly problematic in English and seriously problematic on a couple of other languages.

### W
* **Web Catalog**  A web service, which hosts Patches and manages the upload of their contents (a patch file and associated data).  Runs at Openrepos and is maintained by Andrey Kozhevnikov (CODeRUS) at https://coderus.openrepos.net/pm2/
* **Web Catalog Patch**  Explicitly denotes a Patch from the Web Catalog in contrast to a Patch packaged as an RPM file.  But rather use "Patch from the Web Catalog" to express that.
