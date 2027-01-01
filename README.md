[READ ME.txt](https://github.com/user-attachments/files/37070614/READ.ME.txt)
# Nav Companion 1.6 (NC1)

## Install or update
1. Quit NC1 from the tray icon by the clock, if it is open.
2. Right-click the zip and choose **Extract All**.
3. Double-click **Install NC1.cmd**.
4. It finds the NC1 you already have. **Press Enter** to update it in place. If it cannot find it, type the folder it is in.
5. If Windows warns you about the file, choose **More info**, then **Run anyway** (NC1 is not code-signed).

**Your data stays.** Chats, classes, cards, settings, keys, projects and AI models are kept, and you sign in with the same name and password. The first time a new version opens, it also puts a copy of your data as it was in `data\before-upgrade` inside your NC1 folder.

To move NC1, type a different drive in step 4. Your data is copied there and the old folder is left alone until you delete it.

New here? Type the drive you want (for example **D**), or press Enter for the suggested folder. It downloads about 150 MB. Then create your account. A new install has no accounts or data in it.

The app, AI models, chats and new projects go in the NC1 folder. Only the two small shortcuts are on C:.
If you used the older Nav, its chats and settings are copied over. The old copy stays in `%APPDATA%\Nav`; delete it once you are happy.
To uninstall, quit NC1 from the tray, then delete the NC1 folder and the two shortcuts.

## New in 1.6
- **Pet:** a fox, cat, dog, bunny or panda that greets you each day with something kind. Click it to level up and unlock things to wear, tap a question, or type to it. Typed messages use the brain you picked in Settings.
- **Build has a code editor:** colors, tabs, live checking, find and replace, and Run for web pages, Python and JavaScript. Ask for a change to a file and approve it before it goes in. Python and Node.js need to be installed to run those files.
- **Practice:** a graded test from a topic, a class or a note, under School.
- **Sign in your way:** stay signed in, or use a PIN. NC1 asks about a PIN the first time you sign in, and both are under Settings > You.
- **Starts sooner, rests when idle:** the AI gets ready when you open a chat or click a question box, and lets go after 10 quiet minutes. Change it under Settings > Brain.
- **Smarter:** it thinks longer on hard questions, uses your own notes when they help, and keeps working in very long chats. Two bigger models are in the list for strong PCs. New models need a recent engine: Settings > Brain > **Update the AI engine**.
- **More people:** press **Create an account** on the sign-in screen. Each account has full access to the app and its own chats, notes, keys, pet, add-ons and projects.
- **Smarter tabs:** Home suggests a next step. Ask can sharpen your question. Notes can tidy up, and send to-dos to your route. Settings has a health check.

## New in 1.5
- **Home:** your week as a route line, tasks, focus time and latest chats. Type "lab report friday 5pm" to add a task.
- **Notes:** saves as you type. Summarize, quiz yourself or make flashcards from a note.
- **Ctrl+K:** find any chat, note, deadline or card, or jump anywhere.
- **Chats:** pin, rename, search, save as a file, edit your last question, or try again. Save an answer to Notes.
- **Saved prompts:** type `/` in an empty chat box.
- **Build checkpoints:** the project is saved before every AI change, so you can go back.
- **Backups:** a copy is kept each day you use NC1, for 14 days. Restore from Settings > Data and backups.
- **Look:** switch light and dark with the sun or moon button at the top. Pick any theme color on the wheel under Settings > Look.
- **Updater:** the Self update tab now also looks after Project Sound and project-modme. Say what to change, check it, then use it. It uses the brain you picked in Settings.
- **Study and Focus:** keyboard controls, paste or export whole card lists, breaks, and a timer that stays in the top bar.

## Its brain
**On your PC (the default, no key):** your first message downloads the engine (llama.cpp) and a model (about 1.5 GB). Later it works offline. Pick a bigger model under **Settings > Brain**.

**Google Gemini (optional, smarter):** switch under Settings > Brain and paste a free key from Google AI Studio (18 or older). Google may use what you send on the free tier. Voice typing always needs this key.

## The tabs
- **Home** and **Notes:** see above.
- **Ask:** any question. Choose **Deep think** for the hard ones.
- **Build:** describe an app. It gets its own folder, with a file editor, **Preview**, **Fix with AI** for errors, and **Export zip**.
- **School:** Route, Study, Classes, Focus, Tutor, Simplify and Statistics.

**Speed:** Settings > Brain > **Check my PC** suggests a model. Smaller models answer faster. Change the theme color, text size and light or dark under Settings > Look.

## Make it yours
**Companion**: name it or let it pick its own, choose personality, reply length, how much initiative it takes, color and voice. See and erase what it remembers.

## Building apps
Ask for one ("build me a habit tracker"). Files go in the `Projects` folder inside your NC1 folder.
Simple HTML apps need nothing else. For Python or Node projects, install those first.

## What keeps your PC and privacy safe
- **Commands** are shown to you and run only if you click **Allow once**. A command you allow can do anything your Windows account can, so read it. If it runs a script your companion wrote, you can open that script first.
- Obviously destructive commands are blocked. That list is a safety net and cannot catch everything.
- **File tools** work only inside the projects folder. Changes made by them have an Undo button. Commands do not.
- **Screen viewing** is off every time Nav starts, turns itself off after 15 minutes or when you close the window, and each look is noted in the chat. Those pictures are not saved. With Gemini they are sent to Google; with a local model they stay on your PC.
- The **Screenshot** button is separate: it captures once when you click it, and you see it before sending.

## Shortcuts
- `Ctrl+Shift+Space` opens Ask from anywhere.
- `Ctrl+K` searches everything. `Ctrl+N` starts a new chat.
- `Ctrl+Shift+9` goes back to the previous version of the app. Press it again to return.
- `Ctrl+V` pastes an image. `Enter` sends, `Shift+Enter` adds a line.
- Closing the window keeps Nav in the tray. Quit from the tray icon.

## Your data
Stored in the `data` folder inside your NC1 folder. Use Settings > Data and backups > **Save a backup** now and then, and keep the file on another drive. It holds your attached files but never your keys.

## Changing the code
Install Node.js, open a terminal in the unzipped source folder, then run `npm install` and `npm start`.
