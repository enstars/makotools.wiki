MakoTools uses **next-translate** to load and use translations.

## Translation Source
The source strings file is loaded from different locations, depending on the environment.

On **development**, the files are loaded from `locales/en`. This means you can add new strings during development without having to upload it to our TMS.

On **production**, the files are loaded from [makotools-i18n](https://github.com/enstars/makotools-i18n). This repository is synced with Transifex, our TMS.

> :bangbang: Currently, our source files on the TMS aren't updated automatically to sync with `locales/en`. If you add a new string to `locales/en`, notify a translator coordinator or @kamishirorui

