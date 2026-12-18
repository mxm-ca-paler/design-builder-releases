# Maxima Design Builder: install and connect Claude

A step-by-step guide for QA. It takes about 15 minutes and needs no admin rights.

**Before you start, you need:**
- A Windows PC.
- Your **Maxima Claude account** with Claude Code. If you don't have one, ask your lead.

---

## Part 1. Download Design Builder

1. Open this link in Edge:
   **https://github.com/mxm-ca-paler/design-builder-releases/releases/latest**
2. Scroll to **Assets** and click **MaximaDesignBuilder-Setup-x.y.z.exe** (the numbers are the version).
   Ignore the other files (latest.json, Source code).
3. Edge shows: *"MaximaDesignBuilder-Setup-x.y.z.exe isn't commonly downloaded. Make sure you trust it before you open it."*
   This is expected: the file is new, not unsafe.
   - **Do not click the bin icon.** It deletes the file.
   - Click **…** (the three dots next to it), then **Keep**.
   - A box opens. Click **Show more**, then **Keep anyway**.

   *In Chrome:* click **Keep** in the download bar.

## Part 2. Install Design Builder

1. Open the downloaded file (Edge's Downloads list, or your **Downloads** folder).
2. If Windows says **"Windows protected your PC"**: click **More info**, then **Run anyway**.
3. The Setup window opens. Leave everything as it is:
   - **Designs folder:** `C:\Users\<your name>\Maxima Design Builder` (your designs are saved here, on your PC).
   - **Copy existing designs from:** leave it empty.
   - **Open Design Builder when finished:** keep it ticked.
4. Click **Install** and wait for it to finish.
5. Design Builder opens in its own window with a design called **Practice**. Use it to try things out.

Good to know:
- You can open Design Builder from the **desktop** or the **Start menu**.
- It keeps running in the **tray** near the clock. Right-click its icon there for **Open**, **Designs folder** or **Quit**.

## Part 3. Install Claude

1. Go to **https://claude.ai/download**, download the Claude desktop app for Windows and install it.
2. Open Claude and sign in with your **Maxima** Claude account.
3. Click the **Code** tab at the top to check that it's there.
   If it asks you to install **Git for Windows**, ask IT to install it, then reopen Claude.

## Part 4. Connect Claude to Design Builder (once)

1. In Design Builder, click the **Claude** icon at the top right (or press **Ctrl+L**).
2. Click **Open Claude**. Claude opens in the Code tab on your designs folder.
3. Claude asks a few things the first time. Answer **yes** to each:
   - to open or **trust the folder** `Maxima Design Builder`
   - to use the **design-builder** tools (MCP server)
4. In Claude, type `List my designs` and press Enter.
5. Check that it worked. Claude lists your designs (at least **Practice**), and the Claude tab in Design Builder says:
   **"Claude's last step here: Looked at the designs, just now."**

## Part 5. Your first design

1. In Design Builder choose **File > New design...**
2. Type the **System name**, keep **Start from: TRN, Transaction**, and click **Create**.
3. In Claude, type `/new-design` and paste the request. You can also attach screenshots, a PDF or a Word file. English or Filipino is fine. Answer Claude's questions.
4. Claude's suggestions appear in Design Builder's **Claude** tab (right panel). Red is the current text and green is the proposal.
   Untick anything you don't want, then click **Accept** or **Reject**. Nothing changes until you accept.
5. Open **Checks** (bottom tabs) and fix the red and amber items.
6. Press **Ctrl+S** to save a version, then click **Export** for the Excel file.

More help: in Design Builder, **Help > Guide**.

## Updates

You don't need to download anything again. When there's a new version, Design Builder shows a yellow bar: **"Version x is ready"**.
Click **Update now**. It installs and reopens by itself, and your designs are kept and backed up first.

## If something goes wrong

| What you see | Do this |
|---|---|
| The download disappeared from Edge | You clicked the bin icon. Download it again (Part 1) and use **… > Keep**. |
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| Claude says the **design-builder** tools are missing | Make sure Design Builder is open (tray icon). In Claude, type `/mcp` and reconnect **design-builder**, or start a new session. |
| Design Builder's Claude tab says **"The Claude desktop app is not on this PC"** | Install Claude (Part 3), then reopen Design Builder. |
| "Another copy of Design Builder is already running" | Right-click the tray icon, then **Open**. |
| No **Code** tab in Claude | Your account may not have Claude Code. Ask your lead. |

Send problems to the developer with a screenshot.
