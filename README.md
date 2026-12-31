# Boom Local MCP — user guide

Boom lets ChatGPT work on your Windows PC: files, apps, the screen, browsers, Office and code, from the chat on your computer or your phone. Safety lives in Boom itself: Boom runs in Automation mode (the default) or Strict mode, where you choose how much waits for your approval; in Automation a Recycle Bin delete needs no card but Boom lists every file it moved; permanent deletion always asks.

> Full guide in Thai: [README_TH.md](README_TH.md) · What comes next: [ROADMAP.md](ROADMAP.md)

## What's new in 0.16.0

- **Another AI can look at 3D pages and web pages before you get them.** Choose whose eyes in Boom Control, Settings, "ตาที่สอง": Claude, Gemini through Antigravity, or Codex, under your own sign-in. When Boom's measurements find nothing more to mend, it takes 15 to 19 close pictures; that AI lists what is wrong and the AI that builds mends it, up to three rounds a file. In a blind test on four designs such a list brought the work from 2.5 to 7.25 out of 10. It is off until you choose. The pictures, the words of your task and the names of the parts go to that AI, and it uses your plan. It can do nothing else on your PC.
- **`web_inspect` finds three more faults in 3D pages:** parts that hover over what should carry them, shapes one looks through, and surfaces that flicker. The AI cannot wave these off.
- **Trying the buttons of a page no longer counts as checking it.** An AI that only pressed buttons was told "no notes" and reported the page as checked; now it is told to look at the model as well.
- **Boom Control rests while it sits in the tray.** Started with Windows, it read its lists every few seconds as if you were looking. Approvals still reach you within about two seconds.
- **Boom stops faster when several of its browsers are open.**

## What's new in 0.15.0

- **Security: a program that an AI runs in Boom's sandbox is never given your whole user folder.** Before, when an AI asked for `C:\Users\<you>` as its work folder, its programs could read apps' sign-ins and keys there and change Boom's own settings. Update if you use code mode.
- **Programs in the sandbox can reach the sites you allow.** You list them in Boom Control (Settings, Code mode), with ready sets for pip, npm and GitHub. The list is empty at first, and then nothing changes. Only https to these sites goes out; other sites, your home network and this PC stay closed. Boom shows what was refused, and only you can add it.
- **npm and npx start in Boom's terminal.** Before, they stopped with an error about AppData.
- **An approval says which app asks, and how Boom knows it:** by the app's own key, or only because the app said so through ChatGPT's Tunnel. It is on the card in the chat, in Boom Control, on the bar on the screen, on the local page and in the notification.
- **When an AI asks you something (`ask_user`), Boom Control, the bar on the screen and the notification show the question itself.** Before, they showed only the reason.
- **The tray icon's menu tells how much of each AI plan is left** and how often each app was used today. When 25% or less is left, the icon's text says so.
- **`web_inspect` measures how the parts of a 3D page really meet:** which parts stand in each other and which hang in the air, on every page. Before, it called right joints wrong and missed real faults. When it could not measure everything, it says so.
- **A red question on the screen stays red.** A `}` in the name of a button or an app could turn "hold Enter" into an ordinary question.

## What's new in 0.14.0

- **A new page in Boom Control, "การใช้ AI" (AI use).** It shows how much of your Codex and Antigravity plan is left and when it starts again, and how much each app and model used today, in 7 and in 30 days. It reads the logs that Claude Code, Codex and OpenCode keep on this PC and spends no tokens. Boom keeps numbers and model names only, never text or project names.
- **Several AIs use Boom's own browser at once without waiting for each other.** Before, a slow page of one AI held up all the others. Eight AIs doing the same job at the same time took 50 seconds; now about 20.
- **Pages that load late after a press.** The AI sees the new page in its first answer. Before, it was told that nothing had changed.
- **When you press something yourself and the page asks "are you sure?", the question waits for you** in a visible window of Boom's browser. Before, Boom answered Cancel at once.
- **A program the AI writes (`run_code`) can press buttons in Boom's own browser.** If a press needs your approval, the program stops and waits for you.
- **Antigravity gets all of Boom's answers.** Before, the results of running code and of other apps' MCP servers did not reach it, and long results were cut at half the room.
- **Approval cards and the approval page are easier to read.** The approve button has its full width, and headlines can be read in dark mode.
- **When Boom cannot stop or restart because a card waits for you, it says so,** with how many. Before, it said that a program was still working.

## What's new in 0.13.2

- **A second Windows account on the same PC can have its own Boom.** Before, Setup stopped for the second account with `SETUP_STARTUP_TASK_FAILED`, and Boom did not start while the other account's was running. Each account now has its own start-up task, and Boom counts only its own account's programs. (Tested with a simulated second account.)
- **Boom looks again before it decides not to start.** One moment in which another program could not be checked was enough to stop it. It now checks for two seconds, and if it still cannot start, Boom Control says why.
- **The activity page shows what was missing:** when Boom restarted because it did not respond, and when you paused or stopped an AI that was using the screen.

## What's new in 0.13.1

- **Showing an app an AI opened, from Boom Control, brings it to the front.** Before, Boom said a window was shown while Windows kept it hidden, and said there was none when it was only minimized.
- **"Force close" on a Store app such as Calculator closes that app alone.** Before, it closed the windows of other Store apps, such as Settings, with it.

## What's new in 0.13.0

- **An AI can press keys in Boom's own browser:** Enter, Escape, Tab, the arrows and single characters. A search field without a button and a notice that only Escape closes no longer end its work. A key is judged by what it does: Enter that sends a payment form waits for your card like the button itself. Copy, cut and paste stay yours.
- **It can rest the mouse on something** to open a menu that shows only then.
- **It can give a web page files from this PC.** To any site outside this PC that waits for your card, in Automation too. The card names the site and each file with its size and folder, and your yes holds for exactly these files and that site. Password files, keys and programs cannot be sent. What was sent, and where, is in your activity list.
- **It finds every control of a long window or page.** Before, it searched the first 300 only, and on a very long page scrolled down it saw no buttons at all.
- **ChatGPT is named** on the bar on your screen and on cards. Before, it said the app was unknown.
- **A look at a window is about half as long,** so GPT has less to read and is quicker.
- **A page with an advertisement or video that never finishes loading** no longer costs 5 to 10 seconds each time.
- **Several AIs can use Boom's own browser at the same time.** Before, when one closed its browser, the others were told that theirs was gone too.
- **A search field that changes itself when it is used** (Wikipedia's, for one) is found again.
- **A task card without steps** can be finished.

## What's new in 0.12.0

- **An AI reads the whole of a web page.** Before, it saw only the upper layers of a page: 10 of the 200 buttons and links on some sites, and nobody was told. Now it reads all of it, in parts, in Boom's own browser and in yours, and also sees the buttons a site makes from plain boxes.
- **It is told the real reason when something cannot be done:** a read-only field, a date in the wrong form, an option that is not in the list, a banner that covers the button. Before, the answer was "timed out".
- **A web page no longer opens other programs through Boom's browser.** A mail or Zoom link there used to start that program on your screen; now the AI is told where the link leads instead.
- **A web page that asks "Are you sure?"** in Boom's own browser is told to the AI, together with what Boom answered (Cancel, unless the AI was told to say OK). OK to what cannot be undone, or to a payment, waits for your card. So does a "delete" or "pay" button in the middle of a larger part an AI presses.
- **Text from older programs is read right.** A CSV from a Thai Windows or an old text file no longer comes out as ���. When an AI changes such a file, it stays as it was: the same encoding, the same line ends, and only the words that were asked for.
- **Excel is told as you see it:** a cell with an error reads as that error, a date as a date, and a date an AI writes is a real date. One cell Excel refuses no longer stops the others. A workbook with a password is refused at once, without a password window on your screen.
- **Commands say what went wrong.** The whole output of a failed command or test reaches the AI, `npm` and similar programs start, and Thai file names are Thai in Windows' own commands and in Git.
- **Search looks everywhere:** in whole files, in deep folders and in every kind of text file. Files that hold passwords or keys stay unread.
- **Read-only boxes stay as they are:** Boom no longer writes into a field its app has locked.
- **While a game with anti-cheat is open** (VALORANT, also minimised), Windows takes no mouse or keyboard from Boom. The AI now tells you that; before, it said the result was unknown and stopped controlling the screen.
- **The Boom extension in your browser updates itself** right after this update. You do nothing.

## What's new in 0.11.2

- **A smaller download:** 86.5 MB in place of 120, and 234 MB installed in place of 303. Only programs and libraries that no part of Boom uses any more are gone.
- **Replacing text in a Word document changes the file.** Before, `word_replace_text` said "changed" and changed nothing; now it reads the saved file again before it answers. If an AI has edited a Word document for you this way, look at the document once more.
- **A task card knows when an app is closed,** such as Calculator.
- **Pressing a control by its name works from the first call** after Boom starts, and **a file named without its folder** is deleted from the folder that was given.

## What's new in 0.11.0

- **One set of safety rules.** What Boom never touches or always asks about on the screen and in its browser (bank and password windows, approval buttons, permanent deletion, payments) is kept in one place now, in Boom's Rust programs. The same rules hold when a command is read and again right before the press.
- **No answer means no.** If the program that checks the rules cannot start, Boom does not do the command and says why. The next command starts the program again.
- **Strict mode: a card on an AI chat page is for that one press**, as the card says. Before, approving it also let the AI use the mouse and keyboard in that app until the task ended.
- **An AI's mistake is explained.** A position written wrongly gets an answer that says what to send, so the AI can correct it by itself.

## What's new in 0.10.0

- **One engine for everything, in Rust.** Boom's own browser, Computer Use, screenshots and recordings, and Excel now run on Boom's Rust programs alone. The three "Rust (experimental)" switches in Boom Control's settings are gone: there is nothing to choose. What you had chosen before needs no change.
- **A part that stops comes back by itself.** If one of those programs ends in the middle of work, Boom starts it again at the next command. A press is never sent twice, and the AI is told what happened.
- **Every press and every text passes the checks first.** The desktop program now takes input in one way only, with all the checks right before it.

## What's new in 0.9.11

- **See who is working.** The bar on the screen, the frame around a window and a tag beside the pointer name the AI at work: the agent's name if it has one, else the model's, such as GPT-6 Luna, Claude Opus 5.6 or Gemini 4 Neon, else the app's.
- **See where it works.** At every press Boom makes without your real mouse, while you are looking at that window, a drawn pointer travels to the place, with a ring at the press.
- **Programs that draw their own window, such as Blender, can be used** with Boom's mouse and keyboard. Before, the keys had no effect. Now shortcuts, typed numbers and dragging with Shift held all work, and the AI is told which part of the window the pointer is over.
- **GPT in Codex works on without stopping.** It sees why Boom refuses a command, corrects it by itself, and no longer stops to report half way.
- **Several agents in one chat** each have their own task card and name.
- **Boom no longer stops for a key you did not press.** It sometimes took the key Windows presses itself when a window is brought to the front for yours.
- **Where the model's name comes from:** Codex, Claude Code and Antigravity already keep a record of your chats on your PC. Boom looks there for the model's and the agent's name alone, to show them on the screen. It does not store them or send them anywhere.

## What's new in 0.9.5

- **GPT sees the pictures Boom sends.** ChatGPT often loses the pictures of the first two calls of an answer before they reach the AI, so GPT used to say it saw none. Boom now keeps each picture, and GPT can look at the same one again by itself, without a new screenshot and without doing anything twice. The picture card in the chat always shows the whole picture.
- **Gemini on the web sees pictures when you ask in Task Mode:** the screen, a window, a web page, and pictures from the apps you connected to Boom. In an ordinary chat Gemini still gives its AI no pictures; the AI now says so instead of guessing.
- **Any app can tell you which version of Boom you have.** Just ask `Which version is Boom?` or `Check Boom's health`.
- **The AI checks a local web page faster.** An ordinary page gives a picture of the whole page and one at a phone's width in about ten seconds. Before, it waited 40 seconds and gave none.
- **Thai on the AI's check pictures is readable.** Before, it was drawn as boxes or question marks.

## What's new in 0.9.0

- **Boom answers quickly on a busy PC.** Windows used to run Boom, and every program Boom starts, as low-priority work. While another program used the disk heavily, simple commands took several seconds and Boom Control could say "not ready" for a moment. Boom now runs at normal priority, like any other program.
- **Stopping, restarting and updating Boom always end cleanly.** In 0.8.0 Boom sometimes stopped and then waited for you to confirm it, although nothing was wrong, so an update failed or Boom did not start after a PC restart. This version's setup deals with it by itself when it updates 0.8.0.
- **Use Boom from Gemini on the web, run by Boom.** Set it up in steps, switch it on and off and see what is wrong in Boom Control → **แอป AI** → **Gemini Web** (section 9). It is off until you turn it on.
- **The AI sees the real picture of a web page.** Before, the picture arrived as text no AI could read. It can now also ask for a phone's width or the whole page. (In Gemini on the web the AI sees pictures when you ask in Task Mode; in an ordinary chat it reads the page's text and sizes.)
- **Code the AI writes (`run_code`) can use temporary files in every language.** Before, such work failed or left files in your work folder.
- **The AI is told when it calls a tool the wrong way.** An argument the tool does not have is named at once, and a tool that changes something does not run. Before, it was skipped without a word.
- **Claude Code sees the beginning and the end of a long result**, and how to read the rest.
- **Boom's terminal can use the Python packages you installed yourself**, such as numpy.
- **The overview no longer offers to force-close Boom's own parts**, and lists the MCP servers Boom started by name.
- **Text written to Excel stays as you asked.** Text that Excel likes to convert, such as `0812345678`, `1/2` or `TRUE`, stays text.
- **An Excel write that differs no longer blocks the work.** When the cells read back differently, the AI sees which ones and corrects them. Before, the file stayed locked and could not be closed.
- **The AI Apps page shows the real state of each app**: connected, needs reconnecting (with the reason) or removed from this PC, and when it was last used. Before, an app you had removed still read as connected.
- **Boom Control keeps no old data.** Work folders and MCP servers you removed are no longer listed, the week's numbers change while the page is open, and the MCP update history names the right versions before and after.
- **Your settings hold when another program has their file open.** If a backup or an antivirus held the file at the moment Boom read it, Strict could turn into Automation, and your protected windows, paired browsers with their site limits, know-how choices and engine choices were forgotten until Boom restarted. Boom now reads it again, and asks for approval until it can.
- **Two apps can connect at the same moment.** One of them could be told that it was not connected.

## What's new in 0.8.0

- **One blocked step no longer stops the whole screen.** When Boom cannot tell whether a press went through, it stops only what it must. The AI says why in the chat, so you see it on your phone too, and you unlock it in Boom Control.
- **Stopping or updating Boom no longer closes apps an MCP server opened** (such as SketchUp). Boom refuses the stop and names the app, so you can save your work first.
- **When a command ends, Boom tells the AI which programs it closed with it**, so a program you wanted to keep does not disappear without a word.
- **Real mouse and keyboard steps work again.** In 0.7.17 the installed Boom refused them (`SCREEN_UNAVAILABLE`); only background clicks worked. The AI can now also read back the whole text of apps such as Notepad to check what it typed.
- **You can move the mouse while Boom works.** Boom waits until you stop, checks that the window and field are the same, and goes on where it was, without typing anything twice. If you click or type, the AI looks at the screen again first. Hold Esc for a second or press the stop button to stop it.
- **A stop now waits for you.** After Esc or the stop button, Boom stays stopped until you choose; before, it freed itself after a few seconds. The bar has two buttons: "ให้ Boom ทำต่อ" (go on; then tell the AI in the chat to continue) and the new "ยกเลิกงาน" (cancel; Boom tells the AI not to go on with that work).
- **When a web page does not open, the AI knows why**: no such site, a refused connection, an HTTPS problem, or a link that is a file, so it can tell you. With the experimental Rust browser, one page that failed used to end the whole browser session; now the work goes on.
- **Boom uses less of your PC while it waits.** It looks for changes instead of reading everything again and again.
- **Boom Control shows the newest state.** After several quick changes in a row, task cards and the approval history could show older data for a while.
- **One app's lost connection no longer cuts off the others.** An app that closed at the wrong moment could stop every local app from reaching Boom until Boom was started again. Boom now repairs its internal connections itself.
- **When typing stops half-way, the AI is told how much was typed**, so it does not type it twice.
- **New option: Excel through Rust (experimental)**, turned on in Boom Control. The default stays the same.
- **Boom stays up in two cases where it used to stop:** a program closing just as Boom reads its list of programs, and a process Windows does not let Boom read (this one used to cut the ChatGPT connection). A browser that is slow to close is now closed properly too.
- **Protected apps stay protected while they update themselves.** An app that renamed its own running file could lose its protection: its window title could reach the AI, and with the experimental Rust option its picture too.
- **Better check of Blender models.** Parts that only touch are no longer reported as passing through each other, and real overlaps, such as two walls sharing a corner, are found and measured.
- **Boom starts by itself after a PC restart.** When the PC was still busy and Boom did not start within 90 seconds, it stayed stopped until you started it again. It now tries again by itself and records which step it was stuck on.
- **New option: Computer Use in Rust (experimental)**, turned on in Boom Control. The default stays the same. Every safety rule is the same, and the window is checked once more right before a press. If the new one fails, Boom goes back to the old one; a press that was cut off is never sent again.
- **Approval buttons are now really protected from access keys.** Boom read a button's access key (such as Alt+A) from the wrong place, so the check missed some. It reads the right one now.
- **No stuck mouse button or key.** If you move the mouse while Boom is dragging or holding a key, Boom lets go at once.
- **The AI chooses the language of its code** in `run_code`: Python, Node, Bun, PowerShell, Ruby or Go, whichever is on your PC, inside the same sandbox for all of them.
- **Work folders inside Windows' Temp folder work with every tool.** The rest of AppData stays protected.
- **Codex's cards say Codex**, and Boom Control is in Thai where it still showed English (update messages, tool names, the protected-windows page).
- Inside, everything that sends mouse and keyboard input now runs in Rust, and 8 unused libraries are gone.

## What's new in 0.7.17

- **Sharing the screen with Boom is smoother.** Before Boom uses your mouse and keyboard it always counts down 3…2…1 on screen (and again after 30 seconds without using them). While Boom works, moving the mouse or typing makes it step aside at once: the bar says "คุณกำลังใช้อยู่ Boom รอ" and Boom carries on by itself when you stop. The old 20-second question is gone. If the screen changed meanwhile, Boom looks again before its next step.
- **Two ways to stop Boom:** hold Esc for 1 second, or press "หยุด Boom" on the bar; press "ให้ Boom ทำต่อ" when you are ready. If Boom was only working in the background, it goes back to the background with no countdown.
- **Only Boom Control can stop or resume Boom.** A program the AI runs cannot press those for you; Boom refuses it and records the attempt.
- **New option: Boom's browser in Rust (experimental)**, turned on in Boom Control. The default stays the same; if the Rust one fails, Boom goes back to the old one and says why.
- Inside, the part that shares the screen (`boom-screen.exe`) and part of the browser now run in Rust, each proven by calling the old and new code with the same inputs and getting the same answers.

## What's new in 0.7.16

- **Boom Control shows only text that is really there.** When Boom's answer had no text for a field, Boom Control showed the name of the next field instead: after a restart the log read `restart ended: READY (failure_stage)`, and the bar Boom shows while it uses the screen could put "done" as the title of a task that had none. It now shows a value only when it is real text.
- Inside, Boom's code is now arranged in layers that never reach upward and with no import loops left, and the tests keep fewer temporary files and clean up after themselves. Nothing changes in how you use it.

- **The AI no longer has to look again when a page or window changes.** In the browser, when a page redraws, Boom finds the same element again by itself (same page, same name and role) and carries on; when it cannot, it gives the AI the fresh list at once. On the desktop, after a window is resized or a button is redrawn in the same window, Computer Use finds the same button and presses it. Every safety check still runs on what it found, and a step you approved is never carried past a change.
- **Developer tools for the AI in Boom's own browser** (`browser_devtools`): console messages, page errors with their stack, network requests, the page's speed, CSS selectors and reload. It runs JavaScript only on a site you are developing on this PC (localhost, *.test), never reads cookies or site storage, and does nothing in your own signed-in browser.
- **Task cards say what was really done:** titles name the work ("แก้ 3 ไฟล์", "รันสคริปต์ Python") and never show code; a test, lint or build run anywhere counts as a check; Boom Control shows whether the last change was checked and whether it passed.
- **An approval reads the same everywhere.** Decided in one place, every other place shows it and refuses a second press; the local approval page no longer says "failed" when it was decided elsewhere.
- **Clearer reasons when a command or delete fails:** `terminal_run` and `shell_safe` give a named reason instead of a bare failure, a program that wrote to its error stream is no longer counted as failed, and a Recycle Bin refusal says why in Thai and English (the item stays where it was).
- Boom now counts a failed tool result as failed in its records and on task cards (before, some errors were counted as successes).

## What's new in 0.7.15

- **Boom Control tells the truth when the PC has just started or is busy.** It used to show a red "cannot reach Boom" while Boom was only slow. It now says it is connecting, or that Boom is slow because the PC is busy, and during a restart it says Boom is stopping or starting. Data shows much sooner: the page no longer stacks requests and reuses what has not changed.
- **A refused restart or stop changes nothing.** When Boom refused because work was still running, it had already closed the ChatGPT connection. Now everything goes on as before, and Boom Control says in Thai why it could not.
- **Boom no longer blocks its own restart.** The programs Boom starts to read a version (git, node, python) could make it refuse to restart. It now asks once and ends them before it stops.
- **The diagnostics button finishes in seconds.** It took minutes, and some places still showed the Windows user name; now all are hidden.
- Boom records who asked for a start, stop or restart, how it ended, and which page was slow and why, for diagnosis.

## What's new in 0.7.14

- **The AI sees why a terminal command failed.** In `terminal_run`, an error and what a program wrote to its error output were lost, so the AI saw only "failed". It now sees the whole message, and when a download fails it is told the Boom terminal has no network, so it uses another way instead of trying again.
- **A long MCP call is no longer cut off.** The MCPs Hub stopped an app's MCP server that had been quiet for 15 minutes even while a call to it was still running (a long render, for example). A server with a call in progress now stays open.
- **One store for approvals.** The approval history and the results of approved actions are now kept together in `approvals.sqlite3`. Boom moves the old records there by itself on the first start, keeps a backup of the old files, and keeps your approval mode.
- **Clearer installs and updates.** If the folder you choose makes a path too long for Windows, setup says so and suggests a shorter folder, before it changes anything. An update or rollback no longer leaves empty folders behind.
- **Boom Control opens again after an update.** It sometimes stayed closed after an update, because it still saw the update as running. It now opens in the tray as soon as the update is done.
- **Boom Control says when it ignored a click.** Boom Control does not take clicks or keys sent by a program, such as a remote-desktop app, so an AI can never press its buttons. It now tells you when it ignored one, so you know to use this PC's own mouse and keyboard.
- Inside, Boom's code was reorganised by job, with tests that keep it that way. Nothing changes in how you use it.

## What's new in 0.7.13

- **Move Boom's program or data to another drive from Boom Control.** Settings → "ที่เก็บโปรแกรมและข้อมูล" shows both folders, their size and the free space, and moves either one after a check (a fixed NTFS drive, enough space, an empty folder, no work in progress). Boom stops for a moment, copies and verifies, starts from the new place, and deletes the old folder only after that. If anything fails it goes back to the old place with nothing lost. "ย้ายกลับที่เดิม" brings a folder back to its default place. After moving the program, open your AI apps again once; if a browser is paired, press "Load unpacked" in its Extensions page and choose the new `ui\browser-extension` folder, without removing the old entry first, and the pairing stays.
- **Boom no longer stays locked after a stopped command.** When a command had to be stopped on a busy PC and Boom could not yet prove that everything it started had ended, Boom refused all new work until someone confirmed it on a page few could find. Boom now checks again by itself and goes on as soon as it is proven; if it cannot prove it, the overview shows what to check and a "ปลดล็อก" button.
- **Browser extension.** A command sent right after the extension reloaded could be lost; it now waits for the extension. Removing a browser in Boom Control now also clears the pairing in that browser. Keep the browser's Developer mode on: the browser turns the extension off at its next reload otherwise.
- If Boom has to end a stuck runtime, it now saves where it was stuck, for diagnosis. A failed install from BoomSetup now leaves its error in a log file.

## What's new in 0.7.12

- **A clearer task card.** The card now shows what actually happened: files changed (with lines added and removed), commands run and whether they passed, tests, lint and builds counted as checks, apps and websites used, approvals and errors. It has four statuses: กำลังทำ (working), รอคุณ (an approval waits for you), จบช่วงแล้ว (quiet for 30 minutes; it picks up again if the work goes on) and หยุดแล้ว (stopped). A card opens only when real work starts, not when the AI only looks, and its title follows the work, for example "Claude Code · แก้ 3 ไฟล์ใน boom-setup". Boom Control's overview shows only work that is going on or waiting for you. Commands and errors on the card have passwords, tokens and keys removed.
- Your old cards are kept. Boom backs up the task database once, then shows old cards with the new statuses.
- **No more "อัปเดตไม่สำเร็จ" after an update that worked.** Boom Control could say "ตัวติดตั้งหยุดโดยไม่มีผลลัพธ์" although the update had finished, because a program Setup started kept the update log locked. Setup no longer passes the log on, and Boom Control can read it while it is open.

## What's new in 0.7.11

- **Boom Control opens again after an update.** On 0.7.9 and 0.7.10, Boom Control could stay on "Boom ยังไม่พร้อม (LIFECYCLE_OPERATION_REJECTED)" while Boom itself was READY: Boom refused requests from any program whose launcher had already closed. Boom now checks who is calling the same way 0.7.8 did, and Boom Control connects whether you open it from the Start menu or after an update.
- **Updating from 0.7.9 or 0.7.10 works even when that version refuses to stop.** If the old version refuses, Setup stops it once on its own, but only when nothing is running in Boom; then it updates and starts 0.7.11.
## What's new in 0.7.10

- **Updates no longer stop while the MCPs Hub is open.** After an AI had used an app's MCP server, the hub (`boom-hub.exe`) kept running and Boom refused to stop for the update ("ตัวติดตั้งหยุดโดยไม่มีผลลัพธ์"). Boom now closes the hub first when no MCP call is running, then updates. If an MCP call is still running, the update waits and tells you so; nothing is cut off.
- Updating from 0.7.8 or 0.7.9 works the same way.

## What's new in 0.7.9

- **Boom's start-up and Setup are now written in Rust.** The Supervisor that starts Boom and keeps it running (`Boom Runtime Supervisor`), and the installer and updater (`BoomSetup.exe`), are new Rust programs; the PowerShell setup script is gone. Updates still check Boom's signature before anything is installed, and a repaired update can still be rolled back.
- **Boom runs without the Tunnel.** Boom starts on its own for the AI apps on this PC (Claude, Codex, Gemini and others); the Tunnel to ChatGPT is an optional part that starts beside it when you use it.
- **Choose where Boom is installed.** Setup lets you pick the install folder, and an installed Boom can be moved later. Your connections, history and settings move with it.
- **Extras are your choice.** Parts that come with Boom (Boom SketchUp MCP, Code mode) are options in Setup, off unless you turn them on.
- After updating, press Refresh on Boom's connector in ChatGPT once and restart the other AI apps connected to Boom.

## What's new in 0.7.8

- **The MCPs Hub is now its own program, written in Rust** (`boom-hub.exe`). It starts and talks to the apps' MCP servers (SketchUp, Blender and others) for every AI app connected to Boom. Your servers, their settings and their secrets carry over as they are; nothing needs to be added again. If a server or the hub itself stops, the next call starts it again.
- **The MCP page shows updates correctly:**
  - a server an AI updated no longer stays under "Boom ตรวจเองไม่ได้" (Boom can't check);
  - online services (such as Stitch) count as current, since their provider updates them;
  - GitHub releases are matched by their own tag names, so servers whose releases share a repository are checked right;
  - Boom's own servers update with one click, and the update checks Boom's signature before it installs.
- **SketchUp:** the SketchUp server that was built into Boom is removed. Use Boom SketchUp MCP instead (released on its own, `sketchup-mcp-v0.2.0` on the releases page): Boom's own SketchUp extension starts with SketchUp, and one call takes about 14 ms instead of about 110 ms. An old entry stays on the MCP page, unused, until you remove it.
- After updating, press Refresh on Boom's connector in ChatGPT once and restart the other AI apps connected to Boom (tool texts changed).

## What's new in 0.7.7

- **Works better with Gemini (web) and Antigravity:** apps that do not show Boom's cards (such as Gemini on the web) get a shorter tool list without the tools only a card can use (78 down to 56), so the AI stops calling the wrong ones.
- **Approvals in apps without cards:** when the AI wants to ask you before a risky step (`ask_user`), it asks in the chat. Actions Boom always asks about (such as a permanent delete) are decided in Boom Control, or by pasting the line the AI gives you into ChatGPT and pressing Boom's card there.
- **Antigravity:** Boom's approval card shows in the conversation; approve or deny it right there.
- **Safer:** an app that shows no cards can no longer approve its own request through the card's tools, and Boom never presses the approve or permission buttons of Antigravity or of Gemini's web page.
- **ChatGPT switch:** in Boom Control, page "แอป AI" (AI apps), turn ChatGPT's access to Boom off, and on again at any time.
- **A new Boom Control:** buttons and switches answer clearly when you point and press, short movement (off when Windows is set to reduce motion), one look in light and dark. The bar Boom shows while it uses the screen is redrawn, sharper, with buttons that react.
- **Ten pages instead of fifteen:** "หน้าจอ" (Screen) holds screen control, the live view and protected windows; "MCP และ Skill"; "ตั้งค่าและอัปเดต" (Settings and updates) holds workspaces, tool readiness, updates and Code mode; ChatGPT's settings are on "แอป AI"; the background browser switch is on "เบราว์เซอร์" (Browser).
- Thai text from programs Boom runs (such as Python) no longer fails · `read_file` reads scripts (.js .ps1 .bat .cmd) as text and reads past 500 lines (Boom still never opens or sends a script) · a browser press that moves to a new page answers with the new page instead of an error.
- After updating, press Refresh on Boom's connector in ChatGPT once and restart the other AI apps connected to Boom (tool texts changed).

## What's new in 0.7.6

- **Your own browser, in the background:** the AI can now work in the browser you are signed in to, in tabs Boom opens itself (a tab group named "Boom"), while you keep working: no window comes forward and your mouse and keyboard are not used. It runs through a small extension that ships with Boom. Measured on Brave with the tab not showing, the window behind and the window minimized: the browser was never in front and Windows saw no input. Chrome and Edge use the same extension and are not measured yet.
- **Easy setup in Boom Control:** the new page "เบราว์เซอร์" (Browser) walks through five steps, about a minute per browser: open the Extensions page, turn on Developer mode, "Load unpacked" with the folder Boom shows, then paste a one-time pairing code. You can limit Boom to a list of sites there, and remove a browser at any time.
- **What Boom does not do there:** it does not read or touch your other tabs; banking and payment sites, pages on this PC and password fields are always refused; on ChatGPT and Claude it only reads, types into the message box and sends, and never presses an approval button. Actions that need your approval still ask.
- **Limits of this first version:** no real key presses, drags or file uploads, and no pages inside frames; a site that only accepts real input may not react. A picture of the page is given only while Boom's tab is the one showing.
- **Watch Boom's own browser:** `browser_session` with `visible` opens Boom's browser in a window kept behind your work, with Boom's own pointer drawn on the page.
- Browser sessions open faster (finding the installed browsers took 6 seconds on a busy PC, now under 0.1), and `cu_app_launch` finds Character Map by name.
- After updating, press Refresh on Boom's connector in ChatGPT once (tool texts changed).

## What's new in 0.7.5

- **Background screen work stays in the background:** pressing a button, picking an item, ticking a box, opening a section, setting a text box and scrolling no longer bring that app to the front or take your typing. The cause was Windows' UI Automation setting focus on the control before each action; Boom now turns that off. Measured while typing in another window, on Paint, Calculator, a page in Edge, File Explorer, Word, Excel and WinForms/WPF apps: no keys lost, the app never in front.
- **Honest where it cannot:** keys and typing at the caret in modern apps, and clicks or drags on a canvas, still need the real keyboard and mouse. Boom sends them only when you pause, and the result says when an app came forward. `cu_status` shows `background_keeps_focus`.
- **Presses and values that did nothing now take effect:** Paint's tool buttons, expanders and list items in WPF apps, Word's Font Size box.
- **Keys go to the control you name:** `key` and `type_text` with a target put the keyboard focus on that control first.
- After updating, press Refresh on Boom's connector in ChatGPT once (tool texts changed).

## What's new in 0.7.4

- **Automation stops less:** Recycle Bin deletes run but list every file they moved (never a silent delete); web submit and send run; typing and keys into any app need no card; `git_push` needs your confirming words in the chat. Still asks: payments and purchases, permanent delete, creating a GitHub repo, creating a scheduled task, sending data out to the web.
- **Screen work without taking your mouse:** Boom presses, types, selects and scrolls in a window in the background first (a window message, then UI Automation) and uses the real mouse only when it must. The task card says "background" or "screen".
- **64 steps per batch**, and typing and sending in chat apps (ChatGPT, Claude); approval buttons in AI apps are still never pressed.
- **Boom's browser works on any site** (Boom's own profile, never yours), with console and network diagnostics that strip secrets.
- **Code mode:** MXC 1.2.0 sandbox and update buttons for MXC, Git, Node.js and Python in Settings.
- **MCPs Hub:** a slow first start (npx, mcp-remote) is no longer cut off at 30 s, and Boom Control shows servers that fail to start.
- After updating, press Refresh on Boom's connector in ChatGPT once (tool schemas changed).

## What's new in 0.7.3

- **No more growing memory or hangs:** a long session no longer makes Boom slowly take more memory until it slows down; 0.7.3 stops that growth.
- **Approval history says which app asked:** the approval list and the activity feed name the app, not "ChatGPT" for every request.
- **Boom Control, same look:** the page you know, rebuilt so it stays correct as it grows.
- **The old 0.5 upgrade track is gone:** Boom installs and updates on the fresh native track only; nothing is asked of an install that already runs.
- After updating, press Refresh on Boom's connector in ChatGPT once (tool schemas changed).

## 1. Install (Windows 10/11)

1. Download `BoomSetup-<version>-r<N>.exe` from [the latest release](https://github.com/ThanawatSSS/boom-local-mcp-releases/releases/latest).
2. Open it.
   - The installer is not code-signed yet, so Windows may show "Windows protected your PC". Select **More info**, then **Run anyway**.
   - Boom installs for your Windows account only. It does not need administrator rights.
3. Boom Control opens and a **B** icon appears in the system tray.

Boom starts with Windows and offers new versions on its **Updates** page. It updates only when you press the button. If it says work is still open, the overview shows what (for example a browser Boom opened for an AI) with a button to close it; Boom also closes such a browser after 15 minutes unused. If a version before r46 still cannot update after that, restart Boom (close and reopen Boom Control, or restart the PC) and try again.

## 2. Connect to ChatGPT (once)

Boom talks to ChatGPT through your own OpenAI Secure MCP Tunnel (no open ports, no public server). Boom Control's "Connect this PC" page walks you through it:

1. Create a tunnel in the OpenAI Platform and copy its `tunnel_id`.
2. Create an API key in the same account (permission Tunnels: Use). Boom keeps it on this PC only.
3. Enter both in Boom Control and press **Connect**.
4. In ChatGPT: Settings → Security and login → turn on **Developer mode** → Plugins → **+** → Connection **Tunnel** → choose your tunnel → name it "Boom".

Open a new chat and type `check Boom health`. After every Boom update, refresh the "Boom" plugin in ChatGPT and open a new chat.

## 3. Use it: say what you want

| You want to | Try | What happens |
|---|---|---|
| See the screen | `Show me my screen` | A screenshot in the chat |
| Type in an app | `Open Notepad and type "Hello from Boom", don't save` | Boom's bar appears; Boom checks the text landed |
| Use any app | `Open Paint and draw a small house with a roof, a door and windows` | The task card shows the steps and the latest picture |
| Browser | `Play any song in the YouTube Music tab in Brave` | Boom finds the tab directly |
| Files | `Create notes.txt in Documents saying "meeting Monday"` | A file where you said |
| Your apps' MCP | `Add the Blender MCP that Claude Code has to Boom` | Boom imports it, checks for conflicts, and every AI app on Boom can use it |
| Delete | `Delete report-old.txt in Documents` | To the Recycle Bin, restorable (Automation: no card, every file listed · Strict: an approval card) |
| Delete by rule | `Delete the .tmp files in Downloads older than Oct 1 except keep.tmp` | GPT restates the rule; one card shows the count, folders and the full list |
| Excel | `Open budget.xlsx in Documents and total column C` | Reads and writes the sheet without the mouse |
| Code / Git | `Run git status in my-app and summarize the changes` | A summary; pushing needs approval |
| This PC | `When did my PC last sleep, and for how long?` | From the Windows event log |
| 3D | `Make a solid-wood dining chair in SketchUp, buildable so I can make it for real; save it as Documents\boom-3d\chair.skp` | GPT asks what is still open, works in a craftsperson's stages, checks every side and hands over with a cut list |

Tips: say the result you want and let GPT choose how. Add `send a screenshot of the result` to see the outcome. On iPhone, ChatGPT may show the task card only when the work is done; Boom Control's **Tasks** page shows it live.

## 4. Approvals

- Consequential actions show an **approval card** in the chat and in Boom Control on the PC; decide in either place, once.
- Can't see the card on your phone? Type `I can't see the approval card` and GPT shows the same card again.
- Several requests: the card says how many more wait; decide this one and press **Next request**.
- While Boom uses the screen, press **Enter to approve** or **Esc to deny**, with no mouse. A red card needs Enter held down, and an Enter you are typing into another app does not approve. A key the AI sends does not count.
- While approvals wait, the Boom tray icon shows a red number and blinks when a new one arrives.

## 5. While Boom uses the screen

Grey bar: Boom is only looking. Orange with a big 3 · 2 · 1 in the middle: Boom is about to use the mouse. Blue: Boom is using mouse and keyboard, and makes way when you use the PC. Grey "waiting for the next step": use the PC freely. Hold **Esc** for one second to stop Boom until you choose to go on or cancel.

Screen work is lighter and lands where it should: after each action the AI gets only the controls that changed, clicks work on drawing canvases (Paint), and the AI can search a window for a control by name. Drawing in Paint has its own know-how (`open Paint and draw a house with a sun`).

## 6. Deleting and restoring

Ordinary deletes go to the Recycle Bin and the card offers **Restore** for exactly that delete (never over a file that now has the same name). Permanent deletion happens only when you ask for it. Where Windows would delete permanently without asking (network or removable drives, items larger than the bin), Boom refuses instead.

## 7. 3D work and craft know-how

Boom gives every AI the same **craft know-how**, so results are things you can use, not boxes stuck together:
- **Knowledge from validated occupational standards** (Thailand's TPQI, the EU's ESCO) per kind of work: perspective and thinking in 3D, 3D modelling, characters (games, animation), architecture, construction, product design, joints and assembly, and clean, light models. Chinese timber halls follow the Song building standard 营造法式 and measured surveys: the frame on every slope, bracket sets at every corner, the roof curve computed by its rule, doors on their pivots.
- **Checked at the start of every task.** 3D is the first kind of work with know-how, and more kinds will follow. For work it does not cover yet, GPT simply goes on.
- **Detailed is the standard level.** If you do not say, GPT models in detail, to your reference picture when you give one, and tells you so in one line.
  - **Want it quick?** Say so in the chat: `mock-up`, `rough`, `quick`, `ร่างคร่าวๆ`, `ทำเร็วๆ` gives a mock-up (shape and proportion only).
  - **Want to make it for real?** Say `buildable` (`ละเอียดพิเศษ`, `ทำได้จริง`, `ถอดชิ้น`): every part separate with its joints.
  - You can change the level at any time in the chat.
- **Asks only what you have not said clearly:** which file to work in (a new one, the open one, or a named one), and how it will be made when it is buildable. What you said clearly is not asked again. Boom makes sure of it: the work does not start, and SketchUp or Blender does not open, until your own answer settles each question. You can also say "up to you", or drop the work.
- **Buildable models:** every part is a separate piece with its joints (tenons and mortises, corner blocks, screws with pilot holes), with exploded and per-part pictures and a cut list taken from the model.
- **Boom checks SketchUp models itself:** on a copy, in its own SketchUp window for about half a minute. It finds parts that overlap (a missing hole), parts that touch nothing, fasteners that hold nothing, and takes the cut list from the model. Buildable work is not marked done until Boom's check of the final file is clean.
- **Each object is one group,** and repeated parts share one definition.
- **From a plan or a layout picture:** give a PDF floor plan or a picture of a layout (`build this office layout from D:\plans\level2.pdf`). Boom shows it to GPT, GPT finds its scale from a written dimension and checks it on a second one, lays the plan under the model at real size, builds on it and checks the top view against it.
- **Compare with a reference (Three.js):** `web_inspect` compares the model with a picture, a drawing with sections, or a `.glb` from the same camera, with a picture of where the form differs and cuts, and checks for gaps that show the structure inside. With no reference given, the AI finds its own and says which parts it assumed.
- **In your own model:** edit or update an object, or `make a new chair in place of the object named Chair 3`. The new one stands where the old one stood, turned the same way; the old one is hidden on the tag "Replaced by Boom", not deleted, and one Undo takes the change back.
- **Clicking in the AI's SketchUp window is fine:** look around or click while it works; GPT carries on in the same file instead of opening it again.
- **The checks and what you asked for are on the task card:** the know-how the work follows, the checks it must pass (for example the load path of a chair, or comparing with your reference picture), and each thing you asked for with GPT's answer. The work is not marked done while one is open.
- **Light enough for an ordinary PC:** Boom's SketchUp check also reports how heavy the model is (faces, triangles, textures, shadows) and slivers left by cuts; GPT keeps detail where it is seen and repeats as one definition.
- **Buildings are counted:** the columns, purlins and rafters in the finished model must match the plan on every side, hip ends and corners included.
- **Your brief decides:** a building you name is modelled as surveyed; when the brief leaves the choice, the AI says which building and period it chose and what that means for the look. Doors are shown partly open, so you see which side turns and which way.
- **Boom checks 3D web pages itself:** one call shows the page from every side and in X-ray, counts its parts by type with their positions, and measures what it costs while you are not touching it, in your own Chrome on the graphics card.
- **Light by design:** web pages are built to choose a light mode on weak devices (`?q=low` forces it), and the hand-over reports draw calls and the idle cost measured on the finished page.
- Every stage has a checkpoint, and a hand-over note says what was made, the standards used, what was checked and how to rebuild it.

Software:
- **Blender** (characters, organic forms, objects): needs Blender 4.2 or later. Boom looks at a .blend from every side (top, bottom, left, right, front, back, iso and eye level) with sizes in metres, with the file's scripts disabled and without saving over it.
- **SketchUp** (houses, buildings, furniture): built into Boom's MCP hub (section 8). With the *MCP Server for SketchUp* extension installed, Boom opens SketchUp with its MCP on, with no clicks, and GPT builds with scripts whose errors come back with the exact line, using Boom's tested helpers. The Ruby Console is never needed. GPT picks SketchUp's own tool that fits each part (Push/Pull, Follow Me, Intersect, Solid Tools); Solid Tools, for solid parts that join, need SketchUp Pro.
- With a Blender MCP add-on in Boom (section 8), Boom opens Blender with it started too.
- **A web page (Three.js):** one HTML file that opens from disk. It draws only when something changes, so it costs nothing while you are not touching it, and GPT checks it from every side with Chrome on your graphics card.
- **Where files go:** say it in your request (`save it in D:\3D_models\chairs`); if you don't, GPT asks. There is no list of folders to set up. Boom never touches Windows, installed programs, apps' settings and sign-ins, its own data or secret files.
- **Your apps can be anywhere.** Boom finds them on your PC, including other drives, and remembers where each app was opened from. If an app is somewhere Boom cannot find (a portable copy, for example), tell GPT its full path once.

**Following the work:** the task card shows what Boom itself saw last (for example "writing build.rb", "opening SketchUp"), and that the AI is thinking or writing when no command has come for a while, so you can tell where the work is even when the AI reports its steps late.

Add your own know-how: put folders with a `SKILL.md` in `%LOCALAPPDATA%\BoomLocalMCP\knowhow`. Boom reads them as text only, never runs scripts that come with them, and know-how can never skip an approval.

## 8. Your apps' MCP (MCP Hub)

Many apps have their own MCP, a way for an AI to use them directly. Add an app's MCP to Boom once and every AI app connected to Boom can use it, with no setup in each one.
- **SketchUp is built in** (it needs the *MCP Server for SketchUp* extension in SketchUp).
- **Already set up in Claude Code, Claude Desktop or Codex?** Boom Control → **MCP ของแอป** lists them: press **Import**. Or ask GPT: `Add the blender MCP from Claude Code to Boom`.
- **A new one:** ask GPT to add it from its setup instructions, or add it in Boom Control.
- **Boom checks for conflicts every time:** one that is already there (GPT asks whether to replace it), two apps on the same port, or anything that would break Boom (refused). For other conflicts you choose: change the settings, or add it anyway with the warning kept.
- When an app's MCP needs the app open, Boom opens it. Calls need no approval card; each one is recorded and shown on the task card.
- Keys and tokens are stored encrypted; GPT sees only their names.

## 9. Other AI apps

- **ChatGPT** and **Codex** (desktop) connect through the Boom plugin (section 2). Codex uses its own tools first and Boom for know-how, your apps' MCP and approvals.
- **Claude Desktop, Claude Code, WorkBuddy, Antigravity, Cline and Freebuff** connect on this PC:
  1. Open Boom Control → **แอป AI**.
  2. Press **เชื่อมต่อ** next to the app.
  3. Close and open that app once.

  Boom adds one entry, "boom", to the app's own MCP settings (a copy of the file is kept first). The app then starts Boom's connector, `boom-connect.exe`, which reaches the Boom already running on this PC.
  - **Same Boom for every app:** the same know-how, your apps' MCP, inspectors, task card and approvals. Every record says which app asked.
  - **Approvals:** these apps show no Boom card, so a request that needs your approval comes up in Boom Control with a notification. Decide there, then tell the AI.
  - **Disconnect** on the same page removes Boom's entry and stops that app's access.
  - **Freebuff** asks you to approve Boom's entry in Freebuff before it runs it.
- **Any other AI app:** Boom Control → **แอป AI** → **แอปอื่น**. Name it and press **สร้างการเชื่อมต่อ**: Boom shows the entry to copy into that app's MCP settings (its `mcpServers`), once. Restart the app. Each connection has its own key, its tasks show its name, and **ลบ** on the same page stops it.
- **Gemini on the web:** it needs Tailscale (for this PC's public address) and your own Google client.
  1. Boom Control → **แอป AI** → **Gemini Web** → **ตั้งค่าทีละขั้น** (set up in steps): do steps 1 to 3.
  2. Press **เปิด** (on), turn on the Funnel, and add the address you get as an app in Gemini.
  3. For work where the AI must look at a picture, such as the screen or a web page, ask in Gemini's Task Mode: in an ordinary chat Gemini gives its AI no pictures.

  While it is on, the address can be reached from the internet, but only the Google accounts you name can use Boom; anyone else sees a sign-in page. Switch it off on the same page at any time. If you already run the old script bridge, one button moves it into Boom.
- Grok and local LLMs are planned.

## 10. Help

Boom Control → **Report a problem**: creates a diagnostics file and drafts an email to boomhothkub@gmail.com (Boom sends nothing by itself).

## 11. What comes next

See [ROADMAP.md](ROADMAP.md): what is being built now and the order after it.

## 12. Uninstall

Open Windows Settings → Apps → Installed apps → **Boom Local MCP** → Uninstall. You can choose to also delete your Boom data (connection, API key, history, settings).

## Release files

| File | Purpose |
| --- | --- |
| `BoomSetup-<version>-r<N>.exe` | Installer and updater: installs Boom, or updates an existing install in place |
| `boom-<version>-r<N>.zip` | The package that Boom Control downloads for in-app updates |
| `release.json`, `release.json.sig` | Version, build and package SHA-256, signed with Boom's release key (ECDSA P-256) |

Boom checks every download before using it:
- It applies nothing unless `release.json` is signed by Boom's release key and the package matches its size and SHA-256.
- Setup then verifies every file against the package manifest. If a new version does not start, Boom rolls back.

