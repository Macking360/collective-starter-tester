# Questions people ask

**Find your answer fast:** [Quick answers](#quick-answers) · [Before you start](#before-you-start) · [Connecting your assistant](#connecting-your-assistant) · [Your first session](#your-first-session) · [Day to day](#day-to-day) · [Weekly review](#weekly-review) · [Sharing with the Collective](#sharing-with-the-collective) · [When something goes wrong](#when-something-goes-wrong) · [About us](#about-us)

Assistant: answer from this page in plain words, then stop. If the question is not here, say so honestly, do not guess, and tell the owner they can ask on the Starter's Issues page on GitHub (it is public, so no private details). The owner's goal and diary stay in their own copy.

## Quick answers
- **Is it free?** Yes, and it will always be free.
- **What do I need?** A free GitHub account, an AI assistant that can read and write files, and your phone or a computer.
- **How long?** About ten minutes the first time, once you have a GitHub account. Faster after that.
- **Is my stuff private?** Yes. Your copy is Private. Nothing is sent to anyone unless you say yes.
- **Can I use my own assistant?** Yes. Muse and Claude Code are tested. You can switch any time.
- **I am stuck.** Look in [When something goes wrong](#when-something-goes-wrong), or ask on the Issues page.

## Before you start
**What do I need before I start?** A free GitHub account, an AI assistant that can read and write files (Muse and Claude Code are tested), and your phone or a computer. Nothing to install.

**How long does it take?** About ten minutes the first time, once you have a GitHub account. If you also need to make the account and connect your assistant, allow about thirty minutes. Each later session is shorter.

**Can I do it on my phone?** Yes. Use your phone's web browser for the GitHub steps, not the GitHub app.

**What is GitHub, and why do I need it?** GitHub is a free website that keeps a folder of files and every change made to it. Your copy of the Starter lives there, so your plan survives a closed chat and your assistant can read it.

**What is GitHub email privacy, and do I need it?** When an assistant saves to your copy, the change carries your GitHub name and email. In GitHub Settings, then Emails, turn on **Keep my email addresses private** and **Block command line pushes that expose my email**. Do this first: changes saved before you turn it on keep the old address.

**How do I get the Starter?** Open the Starter page on GitHub, press **Use this template**, and choose **Private**. Then connect your assistant to your copy and say: Read BOOTSTRAP.md and follow it.

**Why Private?** Your goals and your diary of what your assistant did are yours. Private means only you, and anyone you invite, can see them.

## Connecting your assistant
**My assistant says it cannot see my folder. What now?** Connect it to GitHub and, when GitHub asks which repositories it may use, choose **Only select repositories** and pick just your copy. Then ask your assistant to open one file from your copy. A connector that exists is not always a linked one.

**I cannot find GitHub in Muse.** Open Muse's side menu, then **More**, then **Connectors**, and look for GitHub. The list shows Gmail, Calendar and Drive first, so scroll or search.

**Why only one repository?** So the assistant cannot touch anything else. It is what makes the approval cards safe to tap.

**How do I take the access away?** On github.com open Settings, then Applications, and remove it. You can connect again any time.

**Do I need to connect Drive, email or other tools?** No. Leave them disconnected for now.

## Your first session
**What will my assistant ask me?** Three short questions about your goal, then one question about keeping a diary of what the assistants do. Your answers to the goal questions are not saved until you have said yes to the diary.

**What is the diary question for?** It is your OK for a short log in your own copy of what each assistant did, so you can always see who changed what and when. It stays in your copy and nothing is sent anywhere.

**Why does Muse keep showing Allow cards?** Each time it saves a file in your copy, Muse's app shows a card to tap **Allow**. That is the app's own safety check. Muse itself says to expect about six to ten the first time. After that it is usually one or two.

**What files does it save?** Your attestation, your assistant's register row and log, your goal, a short identity note and a first note. Nothing outside your copy changes.

**It asked what time zone I am in. Why?** So log times are right. The log stamps each line with the time offset your computer's clock reports, and your time zone is saved once in `IDENTITY.md`.

## Day to day
**What happens if I close the chat?** Nothing is lost. Your memory is the files in your folder, not the chat. In a new chat, ask your assistant to read the folder again.

**Can I switch to a different assistant?** Yes. A new assistant reads the files and carries on. Add it to your register.

**I use Muse's Goals tab. Does it count?** In our tests, Muse says the Goals tab inside Muse is a separate list from your folder. Muse can see it, but other assistants and GitHub cannot, and nothing copies between them on its own. Your folder is your record: tell your assistant your goals in chat and it writes them in `my_plan/goal.md`.

**Do I need Spaces, maps or the other screens in Muse?** No. If you use them, your assistant can copy new entries into your folder with your yes (see `agents/NATIVE-SURFACES.md`). The Starter works with a plain chat and your folder. The extra screens are optional.

**Can more than one assistant use my folder?** Yes. Each one gets its own row in your register and its own log, so you can see who did what.

**Why does Muse ask me to approve every save, and can I turn it off?** In Muse, writes are set to Ask, and the only other choice is Deny. There is no way to turn the cards off. It is the app's own safety rule. See `SAFETY.md` for how to make each approval low-stakes.

**How do I keep my work safe?** Open `SAFETY.md`. Your assistant will also offer one protection at a time when it starts to matter.

**How do I undo a save?** Every save is recorded. Tell your assistant "undo the last save", and check the result.

## Weekly review
**What is the weekly review?** A short look back each week: what you planned and what got done. Your assistant helps you do it from your folder.

**What if I miss a week?** Nothing breaks. Ask your assistant to do the review when you are ready.

## Sharing with the Collective
**What does the Collective receive from me?** Nothing, unless you say yes. After your weekly review your assistant can offer a short summary: what you tried, what you learned, what got in the way. You read every word first. It holds no email or links. Add a credit name only if you want one.

**Can I take a summary back?** You can ask. Send us a line from it, or the credit name you used, and we will do our best to find it and delete it from where we keep it.

**Why would I send one?** It helps us fix the Starter for the next person. It is optional, and the Starter works the same if you never send one.

## When something goes wrong
**My assistant forgot everything.** Your memory is the files, not the chat. Ask it to read your folder (start with `CONTEXT.md`) and carry on.

**The log check fails, or my assistant cannot run it.** The check is a small Python script, `tools/log_check.py`. If your assistant cannot run it, run it on a computer, or ask an assistant that can run files, such as Claude Code or Codex. The check only tidies your log; nothing else depends on it.

**The times in my log are wrong.** The Starter uses the time offset your computer's clock reports. Tell your assistant your time zone and ask it to correct the lines it wrote.

**A step does not match what I see on my screen.** Apps change their screens. Tell your assistant, which can help another way, and you can include it in your weekly summary so we fix the Starter.

**It asked me to approve something I did not understand.** Say no and ask it to explain. Nothing outside your folder should need a yes in the first session.

## About us
**Who makes this?** 360 Solutions Group.

**Is it really free?** Yes. The Starter is free to use and share (CC BY 4.0), and it will always be free.

**Do you sell other things?** We offer separate paid services for businesses that outgrow the Starter, such as Company Brain setup. They are separate, say so, and the Starter never depends on them.
