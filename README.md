# ChatType changelog

Everything new in [ChatType](https://chattype.ai), newest first. The same list, with pictures, is at [chattype.ai/changelog](https://chattype.ai/changelog).

## 2.31 · Phone-only features, named in the preview

*1 January 2027*

When your phone app uses notifications, maps or Face ID, the phone preview now names them and says they work properly only on a real phone. Open on your phone shows the QR code, so you can try them there. The camera works right in the preview with your webcam. On Pro, Teams and Enterprise.

- **New:** A line above the phone frame names the phone-only features your app uses: notifications, maps and Face ID.
- **New:** Open on your phone, right in that line, shows the QR code to try them on a real phone.
- **New:** The camera works in the preview with your computer's webcam. Your browser asks first.
- **Improved:** ChatType reads it from your app's libraries, so it only shows what your app really uses. × hides it for that project until the app adds another one.

## 2.30 · Failed phone builds, in plain words

*1 January 2027*

When an Android or iPhone build fails, the Build menu now says what went wrong in one plain line, shows the log lines where the build stopped, and tells you what to do next. For problems in the code, Fix in chat sends it all to ChatType, which fixes the code. On Pro, Teams and Enterprise.

- **Improved:** A failed build says what went wrong in one line, like "A library in your app needs a newer Expo than your app uses", with the log lines where it stopped and a link to the full log.
- **New:** Fix in chat sits next to Build again. It sends the problem and the log lines to your chat, and ChatType fixes the code. Then press Build again.
- **Improved:** When the problem is on Apple's or Expo's side, like an Apple agreement to accept or no Expo builds left, it says there's nothing to change in your code and links to the right page.
- **Improved:** A failed hand-off to TestFlight is explained the same way.

## 2.29 · iPhone setup in three steps

*1 January 2027*

Getting your first iPhone build ready is now a short guide in the Build menu. It walks you through your Apple Developer account, a key for ChatType and your app in App Store Connect, and does as much of the work as Apple allows. ChatType never asks for your Apple password. On Pro, Teams and Enterprise.

- **New:** Build, then iPhone, then Set up iPhone app opens a three-step guide that shows where you are and what comes next.
- **Improved:** Drop in the key file Apple gives you. ChatType reads the Key ID from the file name, so you only paste the Issuer ID.
- **Improved:** ChatType registers your app's bundle ID, then gives you every value for App Store Connect's New App form, each with a Copy button.
- **Improved:** After you make the app in App Store Connect, the guide notices by itself within seconds and takes you to Build for iPhone. No need to press Build again.
- **Improved:** If the key's role is too low, the guide says so and shows how to make one with the App Manager role.

## 2.28 · Phone app builds go through the owner

*29 December 2026*

In a shared phone app, Build now works like Publish: a teammate sends the build to the project owner, the owner tries it and approves it, and it builds on the owner's own Expo, Apple and Google accounts. So every build that reaches testers or the stores goes out under the owner's name. On Teams and Enterprise.

- **New:** A teammate presses Build and picks iPhone to TestFlight, an Android app file or Google Play. They see what goes in the build, add a note, and send it to the owner.
- **New:** The owner sees "Tom wants to build for iPhone" in Changes, tries the app in a phone frame, and presses Approve and build or Send back with a note.
- **New:** On Approve and build, the teammate's work goes into the app and the build starts on the owner's accounts. The owner's Build menu says who asked for it and when it was approved.
- **New:** The teammate's chat says when the build was sent and when it was approved.
- **Improved:** In a shared app, only the owner can build, invite TestFlight testers or send the app to the App Store.

## 2.27 · TestFlight inside Studio

*29 December 2026*

Invite testers to your iPhone app without leaving ChatType. After the build reaches Apple, the TestFlight section in the Build menu shows where Apple is with it, invites testers by email, turns on a public link and sends the build to Apple's beta review. It all runs on Apple's own App Store Connect, with your Apple Developer account. On Pro, Teams and Enterprise.

- **New:** Build, then iPhone, then TestFlight: the section shows Apple's status for your build, from processing to beta review to "Testers can install it now".
- **New:** Invite testers by email. Apple sends each one an invite, and they install your app with Apple's TestFlight app. See who was invited and who installed it, and remove anyone.
- **New:** Turn on a public link with one switch, and share it with anyone who should try the app.
- **New:** Fill in Apple's test details once: what testers should try and who Apple can contact. ChatType then puts the build in a ChatType testers group and sends it to Apple's beta review.

## 2.26 · Multiplayer: build one app as a team

*28 December 2026*

Share a project and build it together. Each person works with the AI in their own version, adds finished work to the app, and the project owner decides what goes live. On Teams and Enterprise.

- **New:** Share a project by email or link, and choose who can edit and who can only look.
- **New:** A new task in a shared project starts as your own version, with its own chat and preview. Add to the app combines it with your teammates' work. If two people changed the same lines, you choose, and you can undo it.
- **New:** The Team board shows what is to do, who is working on what, what is ready to check and what is in the app.
- **New:** Your AI can ask a teammate's AI how their part works before it builds on it. It only reads their work and never changes it.
- **New:** Click any part of the app to leave a comment, mention a teammate, or ask the AI to do what the comment says.
- **New:** When a teammate presses Publish, the work goes to the project owner. The owner tries it, reads the changed lines, and approves it or sends it back with a note.
- **New:** See how many credits each person used, and set a monthly limit for each one.

## 2.25 · iPhone and Android apps on every paid plan

*27 December 2026*

Ask for an iPhone or Android app and ChatType builds a real phone app in your own code, with Expo and React Native. Try it in a phone frame in Studio, open it on your own phone, then build it for TestFlight, the App Store and Google Play. On Pro, Teams and Enterprise.

- **New:** Phone apps for iPhone and Android. Say "an iPhone app for my gym" and the agent builds the screens, tabs and data in Expo and React Native, in code you own.
- **New:** The preview shows your app in a real phone frame: iPhone 18 Pro, Galaxy S26, Pixel 10, iPads, and foldables like iPhone Duo and Galaxy Z Fold 7, open or folded. Turn it sideways, switch to dark mode, take a screenshot or record the screen.
- **New:** Open on your phone: scan the QR code with Expo Go and the app runs on your own iPhone or Android phone.
- **New:** Build sends the iPhone app to TestFlight with your Apple Developer account, then to App Store review. The Android app installs from a link first, then goes to Google Play.
- **Improved:** Import an Expo app you already have from a ZIP file or GitHub, and it opens as a phone app, with the phone frame and the QR code.
- **Changed:** On the Free plan, asking for a phone app tells you it starts with Pro, and offers a web app that works well on phones instead.

## 2.24 · Java and Spring Boot apps in the live preview

*23 December 2026*

Spring Boot apps now run in the live preview, in Java or Kotlin, built with Maven or Gradle. Import your project from a ZIP file or GitHub and the preview builds and starts it by itself, with its own test database. On every plan, Free included.

- **New:** Spring Boot apps open in the live preview. ChatType builds them with Maven or Gradle on Java 21, and your API, pages and forms work as they do on your own computer.
- **New:** A React, Vite or Next.js website next to your Spring Boot API runs too: the site and the API start together in one preview.
- **New:** Each preview gets its own test database, and your Flyway or Liquibase migrations run on it by themselves. Your real database is never touched.
- **New:** The ChatType agent builds and fixes your app in Java or Kotlin. Edit a template and the page updates; change the code and the app rebuilds, with any compile error shown in the preview.

## 2.23 · PHP and Laravel apps in the live preview

*22 December 2026*

Laravel apps and plain PHP sites now run in the live preview. Import your project from a ZIP file or GitHub and the preview starts by itself, with its own MySQL or SQLite test database. On every plan, Free included.

- **New:** Laravel apps open in the live preview. ChatType installs the Composer packages, sets up the app key, runs your migrations and seeders, and builds your Vite CSS and scripts.
- **New:** Plain PHP sites run too. ChatType finds the folder to serve, and a site that uses MySQL gets its own database, filled from the .sql files in your project.
- **New:** Each preview gets its own MySQL (MariaDB) or SQLite test database. Your real database is never touched.
- **New:** The ChatType agent builds and fixes your app in PHP. Edit a Blade view and the page updates; add a migration and it runs by itself.

## 2.22 · Streamlit apps in the live preview

*22 December 2026*

Streamlit apps now run in the live preview, next to Flask, FastAPI and Django. Import the project and the preview starts by itself, with its pages and live updates. On every plan, Free included.

- **New:** Streamlit apps open in the live preview. ChatType finds the file you would pass to streamlit run, and the side menu lists your other pages.
- **New:** Change the code and the page updates in the preview, as it does when you run Streamlit yourself.
- **Improved:** More real Python projects start: apps that use Tortoise ORM, Django apps that read their allowed hosts from a setting, and Flask apps started through manage.py.
- **Improved:** When an old package can't install on Python 3.12, the preview names the package and its version, so you know what to update.

## 2.21 · Python apps in the live preview

*22 December 2026*

Flask, FastAPI and Django apps now run in the live preview. Import your Python project from a ZIP file or GitHub and the preview starts by itself. Use it like any other app, with its own test database. On every plan, Free included.

- **New:** Flask, FastAPI and Django apps open in the live preview. ChatType finds how your app starts and installs its packages for you.
- **New:** Each Python preview gets its own test database, with the tables your app's migrations make. Your real database is never touched.
- **New:** Settings your code needs, like API keys, show up so you can add test values. A missing secret key gets a safe stand-in, so the app still starts.
- **Improved:** When a Python project can't run, the preview says why: for example, a folder missing from the upload, or a tool the preview doesn't run yet, like Gradio.

## 2.20 · New models and credit warnings

*22 December 2026*

CT Lite now runs on Claude Sonnet 5.5, CT Pro on Claude Opus 5.5 and CT Max on GPT-6.3 Astra. Claude Opus 5.6 and Claude Sonnet 5.6 are here too. When your credits run low, ChatType tells you before you send, and a task that runs out of credits pauses with your work saved.

- **Changed:** CT Lite now runs on Claude Sonnet 5.5, CT Pro on Claude Opus 5.5 and CT Max on GPT-6.3 Astra. Free builds with CT Lite.
- **New:** Claude Opus 5.6 sits right under the CT models in the model menu, marked New. On paid plans.
- **New:** Claude Sonnet 5.6 is under Add models. On paid plans.
- **New:** With 20 credits or less, a card above the chat box says you're almost out, with Add credits and Upgrade. You can still send.
- **New:** When credits run out in the middle of a task, the task pauses and your work so far is saved. Add credits and press Continue to pick up where it stopped.
- **Improved:** When you're almost out, Home shows what is left this month, and the credits bar in the model menu turns orange.

## 2.19 · Free plan changes

*21 December 2026*

Free now runs the projects you bring in: a ZIP file or a GitHub repository opens with a live preview. Free includes 2 projects and a $2.50 gift towards builds each month. When you need more, upgrade to Pro or add credits.

- **New:** Imported projects, from a ZIP file or GitHub, now open with a live preview on Free.
- **Changed:** Free includes 2 projects. Built, imported and GitHub projects all count. Projects you already have stay open, with their previews.
- **Changed:** With 2 projects, the Send button on Home shows a lock and opens Upgrade. You can also delete a project to make room.
- **Changed:** The Free gift is now $2.50 towards builds each month (250 credits), down from $5. When it runs out, upgrade or add credits to keep building.
- **New:** A preview of a Free project opened in its own tab shows a small Built with ChatType badge.
- **Fixed:** A ZIP that can't be imported no longer leaves an empty project behind.

## 2.18 · Monitor

*8 December 2026*

Monitor watches your live apps day and night. It finds what is broken or unsafe, explains it in plain words, and prepares the fix in a copy of your app with a short video. Nothing changes until you approve. Monitor is included in Pro, Teams and Enterprise.

- **New:** Monitor sits in the sidebar. Add any app you built in ChatType, or any other app by its address.
- **New:** Uptime, errors and speed are checked every few minutes, with a health score for each app.
- **New:** A daily security scan looks for secret keys, files that should never be public, risky code and packages with known flaws. It is free and uses no AI.
- **New:** Fix it prepares the change in a copy of your app, builds it and records a short video. You approve it before it goes live.
- **New:** Review with ChatType agent: when you ask, the agent reads your code like a security reviewer on Claude's best model, and points to the exact lines.
- **New:** Versions lets you put an earlier version of your app back live in one click.

## 2.17 · Multitask, more reliable

*3 December 2026*

Multitask now handles bigger requests and always tells you what it did. Ask for five or six things at once and they are grouped into three helpers that build at the same time. When a message is really one piece of work, the chat says so and runs it as one task.

- **Improved:** Ask for 4 or more things and they are grouped into 3 helpers, like "About + Blog pages". Nothing is left out.
- **Improved:** When a message is one piece of work, a short note says it runs as one task.
- **Improved:** Messages that ran with helpers say Multitask underneath, not Build.
- **Fixed:** A message sent with the Multitask chip on now always runs as Multitask, even right after an update.

## 2.16 · Multitask

*2 December 2026*

Turn on Multitask and one message is split into parts that helpers build at the same time, right inside the chat. You watch every helper's steps live, and when they are all done the chat puts the parts together and answers once.

[Watch the clip](https://chattype.ai/images/changelog/multitask.mp4)

- **New:** Multitask sits next to Build and Plan in the + menu.
- **New:** A card above the message box shows each helper working, with its own steps and time, and Stop all.
- **New:** When every helper is done, the chat finishes the shared files, checks the parts together and answers once.
- **Improved:** The mode you are in now shows as a chip before the model. Tap it to change mode.

## 2.15 · Import from anywhere

*30 November 2026*

A new Import page brings your existing work into ChatType in one place: a GitHub repository, a .zip file, a project from another AI builder, a screenshot or a spreadsheet. The chat starts and the live preview opens as soon as the import finishes.

- **New:** Move projects from Lovable, Bolt, Base44, Replit or v0 with their .zip or GitHub repository.
- **New:** Moving from another builder? Ask for free migration help right from the Import page.
- **New:** An Import section in the + menu, with new Build and Plan icons.
- **Improved:** Pasted screenshots are resized before they are sent, so they send much faster.
- **Improved:** Change GitHub access now opens GitHub's repository picker directly.
- **Fixed:** A picture you send now shows once in the chat, not twice while it sends.
- **Fixed:** The + menu opens downward when there is no room above, so Build and Plan stay on screen.

## 2.14 · `@ask` and `@task` helpers

*29 November 2026*

Type @ in the Studio chat to call a helper. `@ask` answers questions about your project without changing any files. `@task` hands a focused job to a helper agent that works on it and reports back.

- **New:** Find the helpers in the @ menu by typing ask or task.
- **New:** Upload project (.zip) in the Studio + menu turns a .zip into a new project without leaving Studio.
- **Improved:** Uploaded .zip projects keep their images and fonts, so pictures show in the preview.
- **Improved:** The Thinking label moves on during a long first step, so the chat never looks frozen.
- **Improved:** The GitHub docs were rewritten with short clips, tables and troubleshooting.
- **Fixed:** Each reply shows one Live preview link, even while the reply is still being written.

## 2.13 · Teams and Enterprise

*28 November 2026*

Workspaces now have the controls teams and companies need: roles for every member, two-factor sign-in, company login with SSO and an audit log of who did what and when.

- **New:** Workspace roles: admin, editor and viewer.
- **New:** Two-factor authentication on every sign-in, with recovery codes.
- **New:** Company login (SSO) for Enterprise workspaces. Admins can remove it and set it up again.
- **New:** An audit log that shows who did what in the workspace, and when.
- **New:** An Enterprise page where you can book a demo.
- **New:** Teams and Enterprise docs, with screenshots of every setting.
- **Improved:** Billing and workspace integrations are managed by admins only.

## 2.12 · Simpler pricing

*28 November 2026*

The plans page is one clear grid. Pro is $12 a month, Teams is $39 a month for up to 15 seats, and Enterprise adds SSO, the audit log and dedicated onboarding. Yearly plans cost less per month.

- **New:** New accounts get their first month of Pro for $6.
- **New:** Pay as you go: add credits whenever you need more builds, with no renewals.
- **Improved:** Yearly billing costs less per month on every paid plan.
- **Improved:** The Terms of Service and Privacy Policy were rewritten in plain language.

## 2.11 · GitHub, all the way in

*26 November 2026*

Work with your repository without leaving Studio. Open pull requests, see issues and CI checks, get told when new commits land, and pick a branch when you import. Next-step cards in the chat show what to do after each change.

- **New:** Pull requests, issues and CI checks in Studio, with alerts for new commits.
- **New:** Choose a branch when you import, and switch branches from the GitHub bar.
- **New:** Before a push, pick a new branch or main with one tap.
- **New:** Next-step cards appear in the chat, right under the reply they belong to.
- **Improved:** Images and fonts now push and pull with GitHub, so imported sites keep their pictures.
- **Improved:** If a preview fails to build or stays blank, Studio shows the error with a Fix with AI button.
- **Improved:** A cleaner Studio chat: lighter text, a New message pill when you are scrolled up and a redesigned Files changed card.
- **Improved:** New, simpler log in, sign up and password reset pages.
- **Fixed:** Chat text is no longer cut off when the chat pane is narrow.

## 2.10 · Install any npm library

*25 November 2026*

When your app needs a library, the agent asks first. Tap Allow and it is installed and the preview updates, or tap Deny and the agent finds another way.

- **New:** A message rail beside the chat to jump to any earlier message, plus a jump to latest button.
- **New:** One-click GitHub buttons in Studio.
- **Improved:** Imported projects that keep their app in a sub-folder now preview with all their styles.
- **Improved:** The email verification code copies with one tap and pastes even with extra spaces.
- **Fixed:** Import from GitHub on the home screen works again.

## 2.9 · See each step as it works

*18 November 2026*

The chat now shows the agent's work as clear steps with plain names while it runs, then folds them away when it is done, so the answer is easy to find.

- **New:** Customers in Brazil can pay with Pix, for plans and top-ups.
- **Improved:** New model menus on Home and in Studio.
- **Improved:** A refreshed look for Home, Projects and Studio.
- **Improved:** Search shows your recent projects and highlights what matches.
- **Improved:** Projects you work on move to the top of the sidebar, and the order you drag them into is kept.

## 2.8 · Supabase and MCP tools in Studio

*16 November 2026*

Connect a Supabase project from the More menu or from a card in the chat. Once you allow it, the agent can read and change your database for you. You can also switch on MCP tools for each project.

- **New:** ChatType now speaks Portuguese (Brazil), Spanish, German and Turkish. Pick a language in the footer or in Settings.
- **New:** Connect GitHub from a card in the chat, link a repository and push into a folder.
- **New:** MCP tools in Settings under Models, with a project picker.
- **Improved:** Settings and billing open in a centered window over the page you are on.
- **Improved:** The Studio top bar keeps Preview, Share and Publish in view and moves the rest into a menu.

## 2.7 · Live Edit

*13 November 2026*

Point at anything in the preview, type the change next to it and send. The agent gets a screenshot and the details of what you picked, so small visual fixes take one message.

- **New:** A Files tab shows every image in your project as a grid, with search and click to enlarge.
- **New:** Export a project's code as a .zip from the code panel.
- **Improved:** File names now show on the agent's read and edit steps.
- **Improved:** Simpler Share and Publish panels.

## 2.6 · A new chattype.ai and full docs

*11 November 2026*

The website was redesigned from the top, and ChatType now has full documentation at /docs. The Help page has search, topic cards and links into the docs.

- **New:** A Product page that walks through plan, explore, files, code, preview and publish.
- **New:** A Plans page with monthly and yearly prices and a full comparison table.
- **New:** A Community page for meetups, workshops and hackathons.
- **Improved:** A calmer home screen: a centered greeting and message box, with recent projects below.
- **Improved:** One menu across the site that works on every phone from 320px wide.

## 2.5 · Bring a project in as a .zip

*8 November 2026*

Drop a .zip of an existing project on the home screen. ChatType unpacks it into a project with a live preview, and the agent reads it before you ask for changes.

- **New:** Apps you build can have real sign-in, and each user only sees their own data.
- **Improved:** Imported apps with their own page routing now show every page in the preview.
- **Improved:** A chat that stops updating refreshes itself.

## 2.4 · Pull from GitHub, file by file

*6 November 2026*

Bring in new GitHub commits without losing your own edits. You review every file and choose what to keep before anything is written. The agent can also work with GitHub from the chat, and pushes and pull requests only run when you confirm.

- **New:** A Models page in Settings.
- **New:** Drag projects in the sidebar into the order you like.
- **Improved:** Dark mode is now a soft charcoal that is easier on the eyes.
- **Fixed:** Messages with only an image no longer cause problems later in the chat.
- **Fixed:** A project chat no longer loads forever. If it cannot connect, you can reconnect.

## 2.3 · Queue your follow-ups

*4 November 2026*

Keep typing while the agent works. Your follow-up messages wait in a queue that shows how many are lined up, and each one goes out when the last task ends.

- **New:** A to-do checklist shows the agent's plan as it works through it.
- **New:** Email preferences: choose which emails you get, with one-click unsubscribe.
- **Improved:** Small requests are built in one pass.
- **Improved:** Your model choice is remembered across new chats and projects.
- **Improved:** The tablet and phone preview sizes work for every project.
- **Fixed:** Send is never locked when you reopen a project.

## 2.2 · Faster Studio

*24 October 2026*

Projects open fast and you can switch between them without the chat reloading. The preview now shows code changes on its own, with no manual refresh.

- **New:** A simpler Integrations page, with switches for what GitHub may do: issues, pull requests and pushes.
- **Improved:** Usage shows your newest activity first, with the exact cost.
- **Improved:** The finish sound only plays on the tab that sent the task, and only when you are away from the chat.

## 2.1 · Publish with your own domain

*17 October 2026*

Publish a Studio project to a live link in one step, and connect your own domain with live DNS status and automatic www redirects. Unpublish at any time.

- **New:** Share a project with a join link or email invites.
- **New:** Preview your app at desktop, tablet and phone sizes.
- **New:** Studio works on phones and tablets, with a Chat and Preview switch.
- **New:** Drag the divider between chat and preview to resize, or past the edge to hide the chat.
- **Improved:** Projects in the sidebar show when the agent is working on them.

## 2.0 · The new Studio

*15 October 2026*

Studio puts your projects, the chat and a live preview side by side. Choose Build to make changes or Plan to think it through first, and follow the agent's to-do list as it works.

- **New:** A review-style diff with file cards, line numbers and colored changes.
- **New:** An address bar in the preview, with back, forward, reload and open in a new tab.
- **New:** Connect GitHub in one click, on every plan.
- **Improved:** GitHub pushes go to a new branch by default, and you confirm before anything is overwritten.
- **Improved:** Change plans in place, and yearly plans get their credits every month.
- **Improved:** New projects open faster from Home.
