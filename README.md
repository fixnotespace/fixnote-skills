# Fixnote Skills

**English** · [Русский](README.ru.md)

Three free skills for people who work with more than one AI assistant. [Download a skill and try a sample prompt](https://fixnote.space/skills/?utm_source=github&utm_medium=referral&utm_campaign=skills) or open a file below and click **Download raw file**. Attach it to a chat that accepts Markdown and ask the assistant to use it.

| What you want to do | Get the file | Try saying |
| --- | --- | --- |
| Continue a project in a new chat | [Project Handoff](skills/project-handoff/SKILL.md) | “Hand this project over to Claude. Give me the text to paste.” |
| Decide between conflicting answers | [Compare AI Answers](skills/compare-ai-answers/SKILL.md) | “Compare these two replies. Which fact changes the answer?” Paste both replies. |
| Stop repeating a correction | [Remember My Rules](skills/remember-my-rules/SKILL.md) | “For Atlas, start release notes with what changed. Turn that into a reusable rule.” |

You can use the files on their own. With [Fixnote](https://fixnote.space/features/agent-skills/?utm_source=github&utm_medium=referral&utm_campaign=skills), connected assistants can share a project note. Import each file separately. If your browser adds a number to a filename, rename it to `SKILL.md` in its own folder before import.

[See sample results](examples/decisions.md) · [Check a SKILL.md](https://fixnote.space/tools/skill-linter/) · [Try the test cases](examples/checks.md)

## Project Handoff

Start a project in ChatGPT and pick it up in Claude or Codex. Your first assistant writes down the decisions, limits and next task. The next assistant reads that note and gets to work.

**[Get SKILL.md](skills/project-handoff/SKILL.md)** · [See a sample handoff](examples/atlas.md)

### Two messages to try

Replace Atlas with your project name. If your assistants aren't connected yet, [set them up once](#setup).

**1. In the chat where you worked out the details**

```text
Use project-handoff from Fixnote. Hand Atlas over to Claude. Save the handoff in my Atlas folder.
```

The assistant asks up to three questions if details are missing. Look for **Handoff · Atlas** in your folder and a message you can paste into the next chat.

**2. In a fresh chat with the other assistant**

```text
Use project-handoff from Fixnote. Resume Atlas from the note in my Atlas folder. Do the next step and update the same note.
```

**Did it work?** Say you planned a workshop for 10:00 and need an invitation. Edit the time in the saved note to 11:30. Open a new chat and send the second message. The invitation should say 11:30. You should still have just one handoff note.

<a id="setup"></a>
## Set up Fixnote

1. Save [SKILL.md](skills/project-handoff/SKILL.md) to your computer. On GitHub, click the download icon on the file page.
2. Create an **Atlas** folder in Fixnote. Go to **Skills → Import SKILL.md** and choose the file.
3. Open **project-handoff → Projects → Connect to project**. Pick **Atlas**.
4. In **Settings → Fixnote MCP**, choose **Read and write** and **Selected folders and notes**. For this test, select just **Atlas**. Connected assistants can read and edit the contents of that folder.
5. Connect both apps. If they're already connected, check that each can see the folder and the skill.

| Where you work | How to connect |
| --- | --- |
| [Codex](https://fixnote.space/mcp/codex/), Cursor or Claude Desktop on the same computer as Fixnote | Use the button for your app in Fixnote MCP settings. Restart the app. Local access is free. |
| [ChatGPT or Claude on the web](https://fixnote.space/blog/share-memory-chatgpt-claude/) | Turn on Relay in Fixnote Pro. Copy the server address into your AI app’s connector settings and approve access. Keep Fixnote open on a connected device. |

**Can't find the skill?** Ask each assistant to list the Fixnote skills in Atlas. If the tool is unavailable, check your connection and folder access. If the list is empty, check step 3.

## Try it without Fixnote

Attach [SKILL.md](skills/project-handoff/SKILL.md) to the first chat and ask “Use this skill to hand Atlas over to another chat. Give me the text to copy.” Paste the result into the new chat. Attach the same file if needed and say “Resume Atlas.”

This also works with read-only access. The next chat gets only what you copy.

[How Fixnote shares skills](https://fixnote.space/features/agent-skills/?utm_source=github&utm_medium=referral&utm_campaign=project_handoff)

## Further reading

These instructions are original. Related ideas include [linking back to source material](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md), [asking focused questions](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) and [checking the result before claiming success](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md).
