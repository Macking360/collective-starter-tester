# Keeping your work safe

Your assistant offers **one** of these at the moment it starts to matter. You can say "not now". It will offer again later. It never claims a protection is on until you say so, or it has read the setting.

"We tested" means we tried it on a real account. "GitHub offers this" means it exists, but we have not tested it ourselves.

| When | What it is | What you do | Status |
|---|---|---|---|
| Before you connect any assistant | A second step when you sign in, so a stolen password is not enough. Save your recovery codes yourself | GitHub, Settings, Password and authentication: turn on two-factor sign-in with an authenticator app | GitHub requires it for anyone who contributes code; we have not yet tested it on a fresh account ourselves |
| Before the first save | Your email stays private, so saves do not publish it | GitHub, Settings, Emails: turn on **Keep my email addresses private** and **Block command line pushes that expose my email** | We tested |
| When you make your copy | Your copy is Private | Choose **Private** when you use the template | We tested |
| When you connect an assistant | The assistant can touch only your copy | Choose **Only select repositories** and pick just your copy | We tested |
| When you add a second assistant, then every few months | See and remove access you no longer use | GitHub, Settings, Applications: remove what you do not recognise | We tested that the page exists |
| After about two weeks of history, or before a big change | A second private copy that your assistant cannot write to, so a mistake can always be recovered | Make a second private repo and copy your folder into it each month (or ask Claude Code or Codex to do it). Do not connect your assistant to the second repo | We use this on our own repos; the simple version for members is not tested yet |
| When your history matters | Stop the main branch from being rewritten or deleted | GitHub, repo Settings, Branches: add a rule that blocks force pushes and deletion | It worked on our private repos. We have not tested it on a free account, so it may not be available to you |
| If you ever make the copy public, or share a link | Check that nothing private is in it | Read the file list. Turn on GitHub's secret scanning | GitHub offers this |
| When you want to undo | Every save can be reversed | Tell your assistant "undo the last save" | Works in git; we have not run it as a test yet |

## About approval cards
Some apps ask you to approve each save. In Muse, writes are set to **Ask** and the only other choice is **Deny**. You cannot turn the cards off. This is the app's rule, not a fault in your folder. The protections above, and a second copy, make each approval low-stakes: if a save is wrong, you can undo it.
