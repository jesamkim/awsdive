# AWSDive

[한국어](README.md)

**Like Skydive in ChatGPT, AWSDive lets you operate your Mac by talking to it. The model behind it is Claude on Amazon Bedrock, in your own AWS account. A Claude API key works too.**

Hold a shortcut and speak. Claude answers or operates the apps on your Mac for you. Your voice is processed on your Mac, and your conversation history is stored only there. AWSDive is a macOS app that lives in the menu bar.

### [Download AWSDive 0.8.2 (zip 2.8 MB, 6.1 MB unpacked)](https://github.com/jesamkim/awsdive/releases/download/v0.8.2/AWSDive-0.8.2.zip)
For Macs with Apple silicon and macOS 26 or later. Then follow [how to install it](#install).

<img src="images/en/highlight.gif" width="830" alt="Holding the shortcut and speaking; AWSDive works step by step, asks for confirmation and sends a Slack message">

**Watch the video (1 min 45 s, with sound)**: click the picture to download it (mp4, 22 MB). Given a schedule and a guest list and one spoken request, AWSDive fills the calendar, books the dinner and posts a note for the team. Then it finds and fixes an error in the terminal. The video was recorded with automatic approval (YOLO Mode), and where it runs faster it shows the time that really passed.

<a href="https://github.com/jesamkim/awsdive/raw/main/videos/awsdive-en.mp4"><img src="images/en/video.jpg" width="640" alt="Download the AWSDive video"></a>

This is a personal project. It is not an official AWS product and has nothing to do with OpenAI.

## What it does
- **Operates apps**: presses buttons, fills in fields and opens menus. It works in the background, so your pointer and the window in front stay where they are.
- **Answers questions** about what is on your screen. When you only ask, nothing is clicked.
- **Takes pictures and text files**: paste a screenshot or drop a file, then ask about it or say what to do with it. [More](#attaching-pictures-and-files)
- **Remembers the conversation**: "No, not that one, the second one."
- **Carries out long tasks**: work with many steps is done from start to finish. AWSDive shows how far it is, takes in what you add along the way, and tells you at the end what it did and what it could not do. After 30 minutes, or when the screen is locked, it sums up what is done and asks whether to go on.
  - Reads mail or a list to the end and writes what matters into a document.
  - Enters one record after another into a form.
  - Writes a document, reads it again and improves it.
  - Builds a new deck in PowerPoint and saves it in `~/AWSDive`. Decks you already have are left alone.
- **Sorts files**: finds, opens and moves files. It never deletes or overwrites them.
- **Terminals and coding apps**: only at the last step of YOLO Mode, AWSDive types commands in iTerm, Terminal, Orca, VS Code and others, and tells you the result. By default it leaves them alone.
- **Hands over bigger jobs**: reading material and writing documents goes to Claude Code on your Mac, and you are told when it is done. Everything else works without Claude Code.

You can mix Korean and English. Words that were misheard are corrected from the screen and the context.

<img src="images/en/answer.png" width="592" alt="The answer panel with a summary of a mail and what to mention in the reply">

## What's new
**0.8.2**
- **Attach pictures and text files**: paste a screenshot or drop a file on the panel, then speak or type your question. [More](#attaching-pictures-and-files)
- **Waits for an app it has just opened.** Apps whose window comes up late no longer have to be opened a second time. In a terminal, AWSDive waits until it is ready for a command.

**0.8.0**
- **Update from Settings**: click "Check for Updates" under General, and AWSDive finds the new version, replaces itself and opens again. From 0.7.x you replace the app by hand this once. [More](#updating-and-removing)
- **Claude API key**: without an AWS account, use a key from Anthropic's Claude Console. Amazon Bedrock stays the default. [More](#connecting-with-a-claude-api-key)

**0.7.4**
- **Scrolling that lands where you meant**: say "Scroll down", and the page, dialog or side list moves by just that much. At the end, AWSDive tells you that there is nothing further down.

**0.7.3**
- **Blocked Apps**: "What AWSDive Reads" in Settings is now called "Blocked Apps". AWSDive neither reads nor operates the apps you add there, not even in YOLO Mode.

**0.7.2**
- **Works in terminals and coding apps.** Choose "Send / Delete / Terminal" in YOLO Mode, then say something like "Run the tests in iTerm and tell me the result." AWSDive waits until the command is done and reads the output. [More](#yolo-mode-and-terminals)
- **Copies just the code.** When an answer holds code or a command, the button beside it or "Copy Code" copies it without the explanation.

## A long task, for example: a Christmas card in PowerPoint
<img src="images/slides.gif" width="720" alt="AWSDive draws a snowy village and a tree in PowerPoint, one after the other, and then shows the finished card">

Say "Make a Christmas card with a snowy night, and start the slide show when it is done." AWSDive plans the slides, draws them in PowerPoint one shape at a time, looks at the result, corrects it and adds the animation. Say something in between, such as "Let it snow harder," and it takes that in and goes on from where it was.

**Watch it make a Christmas card (2 minutes, in Korean, with sound)**: click the picture to download the video (mp4, 21 MB). It shows about 6 minutes of work, sped up.

<a href="https://github.com/jesamkim/awsdive/raw/main/videos/awsdive-christmas-ko.mp4"><img src="images/christmas.jpg" width="640" alt="Download the video of the Christmas card"></a>

## Requirements
- A Mac with Apple silicon and macOS 26 or later
- One of these. Usage is billed to the account you connect.
  - An AWS account that may use Claude on Amazon Bedrock. Connect with an AWS profile (`~/.aws/config`) or a Bedrock API key.
  - A Claude API key from Anthropic's [Claude Console](https://platform.claude.com)
- Microsoft PowerPoint, only for making slides

<details><summary>IAM permissions</summary>

- `bedrock:InvokeModelWithResponseStream`: to call the models
- `bedrock:ListInferenceProfiles`: to list the models. Without it, the list built into the app is used
- `bedrock:CallWithBearerToken`: only when you connect with an API key
</details>

## Install
AWSDive is not notarized by Apple, so a Mac that has not seen it before does not open it right away. Allow it once, as follows. The pictures were taken on a Mac in Korean; the buttons are in the same places in English.

1. Download [AWSDive-0.8.2.zip](https://github.com/jesamkim/awsdive/releases/download/v0.8.2/AWSDive-0.8.2.zip) and unzip it. Other versions are under [Releases](https://github.com/jesamkim/awsdive/releases).
2. Move `AWSDive.app` to your **Applications** folder, then double-click it. Opened from the Downloads folder, it cannot register its macOS permissions properly.
3. When the window **"AWSDive" Not Opened** appears, click **Done**. Be careful with the blue button: **Move to Trash** deletes the app.

   <img src="images/setup-blocked.png" width="280" alt="The window that says AWSDive was not opened, on a Mac in Korean. Click the lower button, Done">
4. Open **System Settings > Privacy & Security**, scroll down to **Security** and click **Open Anyway**. The button is there for about an hour after step 3.

   <img src="images/setup-open-anyway.png" width="660" alt="Privacy & Security in System Settings. Click Open Anyway, to the right of the line that says AWSDive was blocked">
5. When the window **Open "AWSDive"?** appears, click **Open Anyway** in the middle, then enter the password you log in to your Mac with, or use Touch ID.

   <img src="images/setup-confirm.png" width="280" alt="The window that asks whether to open AWSDive. Click the middle button, Open Anyway">
6. When the AWSDive icon is in the menu bar and the setup window opens, you are done. From now on the app opens right away.

On a Mac that your company manages, "Open Anyway" may not be available. Follow your company's IT policy in that case.

To check that your download is the original, run `shasum -a 256 AWSDive-x.y.z.zip` in Terminal and compare the result with the value in the release.

## First launch
An icon appears in the menu bar, and five steps lead you through the setup.

1. **Connect**: choose an AWS profile, or enter a Bedrock API key or a Claude API key.
2. **Privacy**: see what is sent where, and choose a model.
3. **macOS permissions**: turn on Accessibility, Screen & System Audio Recording, and Microphone. The last two can wait. The first time you ask for slides, macOS asks once whether AWSDive may control PowerPoint.
4. **Speech files**: Apple's files that turn Korean and English into text on your Mac.
5. **Start**: hold the shortcut and say "What is on this screen?"

### What macOS asks
macOS asks a few things while you get started. It checks the Mac password you enter there itself; AWSDive never receives it.

| Window | What to do |
|---|---|
| Accessibility | Click **Allow** in the setup window, and System Settings opens. Turn on AWSDive in the list, and enter your Mac password if asked |
| Screen & System Audio Recording | Turn it on in the same way, then click **Reopen AWSDive** in the setup window. If macOS asks once more when AWSDive looks at the screen, click **Allow** |
| Microphone | Click **Allow** |
| Using "AWSDive Bedrock API key" or "AWSDive Claude API key" in your keychain | Enter the password you log in to your Mac with and click **Always Allow**. With **Allow**, macOS asks again next time. This appears only when you connect with an API key, and once more after each update |
| A keychain window that names **security** and not AWSDive | It comes when you continue a job of Claude Code in Terminal. Click **Allow** here, not **Always Allow**, which would let other programs on this Mac read the key too |
| Controlling Microsoft PowerPoint | Click **Allow**. This appears only the first time you ask for slides |

This is the keychain window. Enter the password and click **Always Allow** on the left.

<img src="images/setup-keychain.png" width="440" alt="The keychain window that asks about AWSDive Bedrock API key. Enter the password and click Always Allow, the button on the left">

## How to use it
| Do this | What happens |
|---|---|
| Hold Control+Shift+Space, speak, let go | Sends your request |
| Press the same shortcut briefly | Opens a text field |
| Paste a screenshot or a file into the text field, or drop it on the panel | Sends it with your next request |
| Click the menu bar icon | Opens and closes the panel. Right-click for the menu |
| Press Esc twice | Stops at once |

Some things to say:

- "Sum up this mail in three lines."
- "Open Outlook and check whether my automatic reply is on."
- "Move only the PDFs from Downloads to Documents."
- "Read all the mail I got this week and put only what people asked me for into a note."
- "Make three PowerPoint slides for our New Year party."
- "Write to the team channel in Slack that I'll be 10 minutes late. Don't send it."
- (with a screenshot and a log file) "Find out from the log why this error comes up."

![The panel listens, works step by step, and shows a confirmation card before it sends a message](images/en/steps.png)

Before anything that is hard to undo, such as sending, deleting, paying, submitting or posting a comment, a confirmation card appears. It goes ahead only when you click the button yourself. Saying yes does not approve it.

### Attaching pictures and files
<img src="images/en/attach.png" width="830" alt="The panel with a screenshot and a log file and a question about an error, and the answer to it">

Press the shortcut briefly to open the panel. Paste a screenshot (Command+V), or drop pictures and text files on the panel. Files copied in Finder can be pasted, too. Then type, or leave the panel open, hold the shortcut and speak. They go along with your request.

- **Pictures**: png, jpg, heic, webp, tiff and gif (the first frame only). If the longer side has more than 2000 pixels, the picture is made smaller. The place and time a photo was taken are left out.
- **Text files**: txt, md, csv, json, html, logs, code and any other file that holds plain text, whatever its extension.
- **Limits**: up to 10 at a time. Of a file with more than 100,000 characters only the beginning is sent, and it says so below the name. A file that would bring the total above 150,000 characters is not added, and AWSDive tells you.
- **Not possible**: PDFs, documents such as Word, Excel and PowerPoint, folders, and pictures over 60 MB. Open a PDF or document on the screen and ask about it there.
- **Keys and passwords**: text files with a private key or a key of Bedrock, Claude, AWS, OpenAI, GitHub, Google or Slack are not added. Other keys and passwords are not recognised, nor is anything in a picture, so check before you add a file.
- With something attached, AWSDive does not read the window in front first. If it should look at that too, say "Look at this window as well."
- After sending, you can go on asking in the same conversation. If you close the panel before sending, the attachments are gone.

### YOLO Mode and terminals
In **YOLO Mode** the cards approve themselves. Choose it in the General settings or in the menu.

| Step | Done without asking |
|---|---|
| Off (default) | Nothing |
| On | Opens links, clicks, moves files and so on. Still asks before sending, deleting, paying, submitting and posting a comment |
| Send / Delete / Terminal | Everything, including sending, deleting, paying, submitting, posting a comment and terminal commands |

![A card before a command that is hard to undo, and an answer with a button that copies just the command](images/en/terminal.png)

Even at the last step a card appears for:
- **Commands that are hard to undo**, such as deleting a whole folder, `sudo`, erasing a disk, a forced push or deleting cloud resources
- **Passwords and codes**: when a terminal asks for one, the card shows it covered, and it is entered only when you click the button yourself.
- **Quitting a terminal or coding app**

**Use it with care.** A terminal can do everything that you can do on this Mac. AWSDive asks before commands that look dangerous, but it cannot recognise all of them, and text on the screen may mislead the model. The terminals in Orca and VS Code cannot be read as text, so a question for a password there may be missed. A password that it enters also goes to the model you connected, on Bedrock in your AWS account or at Anthropic, so type any password that is not just for an exercise into the terminal yourself.

## Settings
<img src="images/en/settings-general.png" width="692" alt="General settings with language, talk shortcut, YOLO Mode and updates">

| Setting | Default | Choices |
|---|---|---|
| Language | The language of your Mac | 한국어, English |
| Talk Shortcut | Control+Shift+Space | Any combination that macOS does not use itself |
| Sign In With | AWS profile | AWS profile, Bedrock API key, Claude API key |
| Route | `us.` | `us.`, `global.` and whatever else your account offers. Not used with a Claude API key |
| Model | Chosen at the first launch | Fable, Opus, Sonnet, Haiku |
| Context | 1M | 1M, 200K |
| Microphone | Automatic | Every connected microphone |
| Check Automatically Once a Day | Off | When it is on, the menu tells you about a new version. Nothing is installed until you click |

When you change the model or the login, a short request tests it first. It is saved only when it works.

### Connecting with a Bedrock API key
<img src="images/en/settings-model.png" width="692" alt="Model settings, signed in with a Bedrock API key and connected">

Make a key under "API keys" in the Amazon Bedrock console and paste it in Settings, under Model. It is saved in the keychain of your Mac.

- **Use a short-term key.** It works only in the region where you made it and expires within 12 hours. Then you replace it with a new one.
- **Avoid long-term keys.** Anyone who gets hold of one can use it until it expires or is deleted.
- If you can use an AWS profile, it is safer, and there is no key to replace.

### Connecting with a Claude API key
Make a key (`sk-ant-…`) on the [API keys page of the Claude Console](https://platform.claude.com/keys/api-keys) and paste it in Settings, under Model. If the page first offers other ways to connect, choose **Somewhere else**. Set its Scope to **one workspace**; keys for a whole organization and Admin keys do not work. It is saved in the keychain of your Mac.

- Anthropic bills you, not AWS. You need credit in the Claude Console; without it, even a good key gets no answer.
- Text and screen contents go to Anthropic and not to an AWS account.
- No AWS region is used. Where requests are processed follows the workspace settings in the Claude Console; the default is `global`, without a limit.
- Anyone who gets hold of the key can use it until it expires or you delete it. Choose an expiration when you create it, and set a spend limit in the Claude Console.

## What is sent where
- **Your voice** is turned into text on your Mac and never leaves it. It is not saved to a file.
- **Text and screen contents** go only to Amazon Bedrock in the AWS account you chose, or only to Anthropic if you connected with a Claude API key. Nothing is sent to the maker of the app. AWSDive reads only the window in front or the one you name. In Settings you can turn off window images, and AWSDive neither reads nor operates the apps you add to "Blocked Apps".
- **Pictures and text files you attach** go to the same place only. Their names and folder paths go along, and they are sent again with each request of the same conversation.
- **30-day retention**: on Bedrock, AWS keeps what is sent to Opus 5.6 and Fable for up to 30 days. This does not apply to Opus 5.5, Sonnet and Haiku. With the Claude API, Anthropic deletes what is sent to any model within 30 days on its standard terms, and may keep content flagged as violating its usage policy for longer. Anthropic staff may review content flagged by automated safety checks.
- **Checking for updates** asks GitHub for the newest version and nothing else. Nothing about your use or your Mac is sent.
- **History** stays on your Mac for 7 days. You can turn it off or delete it in Settings. Of attachments, only the names are kept.
- Password managers and the password fields of apps are never operated. Terminals and coding apps are operated only when you choose "Send / Delete / Terminal" in YOLO Mode.

Decide for yourself whether you may send customer or company data, based on your company's rules.

## Updating and removing
**Update (from 0.8.0)**: click **Check for Updates** under General in Settings, then **Update** if there is a new version. AWSDive closes for a moment and opens again as the new version.
- Your settings and macOS permissions stay, and you do not have to click "Open Anyway" again.
- If you sign in with an API key, macOS asks for the keychain password once. Enter it and click **Always Allow**.
- A download whose signature differs from the app you have, or that was changed, is not installed. If the new version does not open within a minute, the old one comes back.
- AWSDive has to be in the Applications folder.

**From 0.7.x to 0.8.0 or later**: this once, quit AWSDive and replace `AWSDive.app` by hand. Your settings and macOS permissions stay. You may have to repeat steps 3 to 5 of [Install](#install) when you first open it.

**Remove**: turn off "Open at Login" in Settings, quit AWSDive, and delete:
- `AWSDive.app` in the Applications folder
- the folder `~/Library/Application Support/AWSDive` (settings and history)
- if you used an API key, the items `AWSDive Bedrock API key` and `AWSDive Claude API key` in the Keychain Access app

## Troubleshooting
| Problem | Solution |
|---|---|
| The app closes or does not open | Follow steps 3 to 5 of [Install](#install) and click **Open Anyway**. If the button is not there, open the app once more and look again |
| macOS keeps asking for the keychain password for AWSDive | Enter your Mac password and click **Always Allow**, not **Allow** |
| macOS did not let AWSDive replace itself | Turn on AWSDive in System Settings under Privacy & Security > App Management, then try again |
| A file cannot be added | Only text files and pictures can be added. Open a PDF or Office document on the screen and ask about it there. For a folder, add the files in it |
| The AWS login has expired | Run the command shown in the message in Terminal, for example `aws sso login --profile NAME` |
| Opus 5.6 needs a data retention setting | Choose Opus 5.5 or Sonnet in Settings, or talk to the administrator of the account |
| A permission is on but shown as off | Remove AWSDive from that list in System Settings and add it again |
| AWSDive is not allowed to control PowerPoint | In System Settings, under Privacy & Security > Automation, turn on Microsoft PowerPoint below AWSDive |
| No speech was heard | Choose a microphone in Settings, under Voice, and test it with "Speak for 3 Seconds" |

## License and credits
AWSDive is released under the [MIT License](LICENSE).

Parts of the tool that operates the screen are based on [Freefall](https://github.com/walidboulanouar/freefall) (MIT License, Copyright (c) 2026 Freefall contributors). The full text is in [NOTICE.md](NOTICE.md) and inside the app, in `Contents/Resources/NOTICE.md`.

Designed by jesamkim
