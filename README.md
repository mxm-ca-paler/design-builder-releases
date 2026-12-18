# Maxima Design Builder: install and connect Claude

For QA. About 15 minutes. No admin rights needed.

**You need:** a Windows PC and your Maxima Claude account (with Claude Code). If you don't have one, ask your lead.

## A. Install Design Builder

1. Open **https://github.com/mxm-ca-paler/design-builder-releases/releases/latest**.
2. Under **Assets**, click **MaximaDesignBuilder-Setup-x.y.z.exe** (the version number may differ). If the browser warns about the download, choose **Keep**.
3. Run the file. If Windows says **"Windows protected your PC"**, click **More info**, then **Run anyway**.
4. Leave the designs folder as it is (`C:\Users\<you>\Maxima Design Builder`), keep **Open Design Builder when finished** ticked, and click **Install**.
5. Design Builder opens in its own window. You can also open it from the desktop or the Start menu. It keeps running in the tray near the clock: right-click the tray icon, then **Quit** to stop it.

## B. Install Claude

1. Download the Claude desktop app from **https://claude.ai/download** and install it.
2. Open it and sign in with your **Maxima** Claude account.
3. Click the **Code** tab once to check that it's there. If it asks you to install **Git for Windows**, ask IT to install it, then reopen Claude.

## C. Connect them (once)

1. In Design Builder, click the **Claude** icon at the top right (or press **Ctrl+L**), then **Open Claude**.
2. Claude opens on your designs folder. Answer **yes** to:
   - "Open this folder?" / **trust the folder**
   - using the **design-builder** tools (MCP server)
3. In Claude, type: `List my designs` and send it.
4. Check that it worked. In Design Builder's Claude tab, the line under **Open Claude** should say **"Claude's last step here: Looked at the designs, just now."**

## D. First try

1. In Design Builder, choose **File > New design...**, type the **System name**, pick **Start from: TRN, Transaction**, and click **Create**.
2. In Claude, type `/new-design` and paste the request (English or Filipino is fine).
3. Claude's suggestions appear in Design Builder's **Claude** tab: **Accept** or **Reject** each one. Nothing changes until you accept.
4. Press **Ctrl+S** to save a version, then click **Export** for the Excel file.

Full guide: in Design Builder, **Help > Guide**.

## If something goes wrong

| What you see | Do this |
|---|---|
| Claude says the **design-builder** tools are missing | Make sure Design Builder is open (tray icon). In Claude, type `/mcp` and reconnect **design-builder**, or start a new session. |
| Design Builder's Claude tab says **"The Claude desktop app is not on this PC"** | Install Claude (step B), then reopen Design Builder. |
| "Another copy of Design Builder is already running" | Use the tray icon's **Open**. |
| A yellow bar saying **"Version x is ready"** | Click **Update now**. Your designs are kept and backed up first. |

Send problems to the developer with a screenshot.
