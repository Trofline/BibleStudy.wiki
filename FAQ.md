# FAQ

## Does BibleStudy cost anything?
No. It is free software under the [MIT license](https://github.com/Trofline/BibleStudy/blob/main/LICENSE). No account, no subscription.

## Are Bible texts included?
No. Translations, commentaries and data are downloaded on request from their **original sources**. Each translation's license is shown in the footer and under *Settings → Sources and licenses*. Only freely licensed sources are used. All sources: [THIRD-PARTY-NOTICES](https://github.com/Trofline/BibleStudy/blob/main/THIRD-PARTY-NOTICES.md).

## Does the program need the internet?
To download translations and data the first time, yes. After that it works offline with the downloaded data.

## Where is my data?
Installed: in `%LOCALAPPDATA%\BibleStudy`, separate from the program. Updates and reinstalls leave it untouched, and a backup is made before every update. Portable: in the **Data** folder next to the program. When you uninstall you are always asked whether to keep the data.

## Why does Windows warn me at start?
The program is **not code-signed yet**; a certificate costs money, and an application to a foundation for open-source projects is planned. The installer and all files have checksums (`SHA256SUMS.txt` with every release) so you can verify nothing was changed.

## Does it run on Mac and Linux?
There are packages for Linux and macOS (Apple silicon and Intel). They are built on Windows and have so far been started on **one Intel Mac** only; everything else is untested. Feedback is welcome: [Issues](https://github.com/Trofline/BibleStudy/issues).

## Can I import my own translation?
Yes, under *Settings → Import own translation*. Imported texts stay on your computer and are for your private use only. In the translation button you can give each translation your **own name** with the pencil icon.

## Can I study together with others?
Yes: directly with one other person, encrypted, without a server and without an account. You exchange two short codes. Then chat, shared verses and documents, and following each other's passage work.

## Is there AI?
Optional. An **MCP server** lets Claude operate the program, and with **Ollama** a local AI runs where no data leaves your computer. Everything above works without either.

## How do I report a bug or a security problem?
Bugs and wishes as an [Issue](https://github.com/Trofline/BibleStudy/issues). **Please do not report security problems publicly**; use the *Security* tab of the repository (*Report a vulnerability*), see [SECURITY.md](https://github.com/Trofline/BibleStudy/blob/main/SECURITY.md).

## What instruction does the AI get by default?
The AI window starts with a short instruction that has a clear stance: the Bible alone is the measure (Sola and Tota Scriptura), Scripture explains Scripture, no quoting Bible text from memory, no teaching authority of its own, and several readings shown with pros and cons where the text allows them. It is only a starting point. Under *Settings → AI and MCP* you can edit it, clear it, restore it, or switch to **Neutral** (no stance).
