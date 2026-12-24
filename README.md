# NoteBoc

<img src="https://raw.githubusercontent.com/kompella-sr/NoteBoc-releases/main/logo.png" width="96" alt="NoteBoc logo">

*Your data, Boc-protected.*

**[Download the latest version](../../releases/latest)** for Windows 11 or a Mac with an Apple chip.

NoteBoc is a lab notebook for synthetic chemists. Each entry holds a reaction's scheme, reagent table, protocol,
and NMR.

## What NoteBoc does

- **Imports ChemDraw** files or whole folders of experiments, making one entry per reaction step with its reagent
  table filled in.
- **Calculates amounts** from a structure, nickname, or IUPAC name: MW, formula, mmol, and equivalents.
- **Checks NMR** from a Bruker zip or MestReNova export, predicting the shifts and giving a confidence
  estimate that you made the expected product, for you to accept or reject.
- **Maps routes** by linking each starting material to the entry that made it, and shows every step, its runs, and
  the overall yield in the Route map.
- **Finds past work** by comparing runs of the same reaction, finding similar reactions, and searching by text or
  structure.
- **Shares with your lab** through an encrypted OneDrive, SharePoint, Dropbox, or Google Drive folder.
- **Works with Claude,** which can help troubleshoot reactions or suggest methods based on earlier experiments by you
  or your labmates.
- **Exports** Excel, PDF, CSV, SDF, ChemDraw, and a complete archive (.zip).
- **Runs on your computer,** going online only for PubChem lookups and the update check.

## Install

NoteBoc requires Windows 11, or a Mac with an Apple chip and macOS 14 or later.

1. From the [download page](../../releases/latest), download
   `NoteBoc-<version>-setup.exe` for Windows or `NoteBoc-<version>-mac.dmg` for a Mac.
2. Install it:
   - **Windows:** Run the file. If Windows shows "Windows protected your PC", choose **More info**, then
     **Run anyway**.
   - **Mac:** Open the file and drag NoteBoc to Applications. The first time you open NoteBoc, macOS blocks it. To
     allow it, open **System Settings ▸ Privacy & Security** and choose **Open Anyway**. On macOS 14, right-click
     NoteBoc and choose **Open** twice instead.
3. Open NoteBoc and enter your name, initials, and a password. See [First start](#first-start).

If a Mac says NoteBoc "is damaged and can't be opened", run this command in Terminal, then open NoteBoc again:

```bash
xattr -dr com.apple.quarantine /Applications/NoteBoc.app
```

**Updates.** NoteBoc checks for updates once a day. When a bar appears at the top of the window, choose
**Update now**, and NoteBoc installs the update and restarts. To check right away, choose **Help ▸ Check for
updates…**. To turn off the daily check, use **Settings ▸ Updates**. On a Mac, NoteBoc can update itself only from
a folder it can write to, such as Applications.

**Uninstall.** On Windows, choose **Settings ▸ Apps ▸ Installed apps ▸ NoteBoc ▸ Uninstall**. On a Mac, drag
NoteBoc to the Trash. Your notebooks are kept. See [Your data](#your-data).

## Entries

This table lists the everyday tasks in an entry:

| To | Do this |
|---|---|
| Start a notebook or entry | Choose **New notebook** (Ctrl+Shift+N) or **New entry** (Ctrl+N). |
| Repeat a reaction | Choose **New from previous** (Ctrl+D) to make a linked copy of an earlier entry. |
| Save | NoteBoc saves automatically. To save right away, press Ctrl+S. |
| Comment | Open the **Comments** tab and choose **Post** (Ctrl+Enter). Locked entries accept comments. |
| Record a reagent's source | Choose **Columns** and check **CAS number**, **Vendor**, **Catalog no.**, and **Batch (lot)**. To fill in a CAS number from PubChem, choose **Look up CAS**. To see a reagent's source, click its structure in the scheme. |
| Use one starting material from several bottles | Add one reactant row for each bottle, and NoteBoc adds the rows together for the scale, equivalents, and yield. If two molecules of it form one product, as in a Claisen condensation, enter half of it as a reagent instead. |
| Paste rows from Excel | Copy the cells in Excel, click the first cell to fill in the table, and press Ctrl+V. If you copy the column names too, such as "Mass (g)", their units apply. Otherwise, a number without a unit is in mg, mL, mmol, or M. |
| Undo a removal | Right after you remove a row, a ChemDraw scheme, or a property, choose **Undo** or press Ctrl+Z. |
| Work at the bench | Choose **Bench view** (Ctrl+Shift+B) for a larger table with masses and volumes in bold. |
| Make an entry view-only | Choose **Lock entry** (Ctrl+Shift+L). |
| Find an entry | Choose **Search** (Ctrl+K). |
| Remove an entry | Choose **Move to trash…**. To restore it or delete it for good, open **Trash**. |

**Units.** Type an amount with its unit, such as "250 uL" or "1.2 g". A number without a unit keeps the cell's unit.
Type 1500, not 1,500, because NoteBoc does not accept a comma between thousands. Exports use mmol, mg, and mL.

**Warnings.** A line above the scheme names the rows to check, such as a yield above 105%, a product that might be a
dimer, or a name that an earlier version of NoteBoc misread. To go to the cell, click the warning.

## ChemDraw and structures

**Import ChemDraw** (Ctrl+I) makes one entry per reaction step from a `.cdxml` or `.cdx` file and fills in the
reagent table. The file is attached to the entry. If NoteBoc does not recognize a name, it asks you once.

**Import notebook folder** (Ctrl+Shift+I) turns a folder of experiments into a notebook:

- Name each experiment's folder or files by its code, such as `XY-6-013`. Stage folders such as `07 Cbz Aldehyde`
  are fine.
- Imported experiments keep their numbers, so `XY-6-013` stays entry 13. Your next new entry is numbered after the
  last one.
- ChemDraw files fill in the reaction tables. A one-pot sequence drawn as several steps becomes one entry.
- Bruker zips and MestReNova ASM (.json) exports become spectra, and NoteBoc checks the ¹H and ¹³C ones. Other files,
  including `.mnova` files, are attached.
- To add the experiments to a notebook you already have, choose it beside **Into**. They get that notebook's next
  numbers.
- You see a preview before anything is imported. If you import the same folder again, NoteBoc adds only new
  experiments. Your folder is not changed.

If your experiments are named another way, see
[Importing a folder named your own way](#importing-a-folder-named-your-own-way).

**Typing a structure.** In the **Structure** column, type a SMILES string, a nickname such as Boc-Gly-OH, or an
IUPAC name. In the **Name** column, a nickname or IUPAC name also fills in the structure.

**Drawing a structure.** NoteBoc has a built-in structure editor:

- **One structure:** Double-click it in the scheme, or right-click its row and choose **Edit structure…**. When you
  choose **Apply**, NoteBoc updates the MW, formula, and amounts, and keeps the name and mmol.
- **The whole scheme:** Choose **Edit** above the scheme. Put reactants left of the arrow, the product right of it,
  reagents above it, and solvents below it. When you choose **Apply**, NoteBoc updates the table and asks before it
  removes rows. Your ChemDraw file is not changed.

**Built-in names.** NoteBoc includes 516 ChemDraw nicknames and about 130 common reagents and solvents. It reads
simple salts, such as CuI and MnBr₂, from their formulas. To add your own nickname files, choose **File ▸ Add
nicknames…**. NoteBoc asks you about any other name once and remembers your answer.

**PubChem.** NoteBoc looks up a row only when you ask. During an import, choose **Find** beside an unknown name to look
up its structure. To get a row's density, bp, and mp, right-click the row. To find a structure, NoteBoc sends the row's
name. For other lookups, it sends the row's structure, or its name if it has no structure. It asks for your permission
before the first lookup, and each time before it sends a product. **Look up CAS** never sends a product.

## NMR

To add a spectrum, open the entry's **NMR** tab, choose **Add spectrum…**, and add one of these files:

- **A Bruker zip file.** NoteBoc processes the raw data itself. The unpacked files can take up to 500 MB.
- **A MestReNova export.** In MestReNova 16 or later, choose **File ▸ Save As** and the format **ASM (.json)**. Your
  own integrals make the check stronger.

Then choose **Run analysis**. NoteBoc predicts the spectrum of the expected product, compares it with your spectrum,
and calculates the probability that your spectrum confirms the product. The calculation uses the DP4 method, which
also weighs other products the reaction could give. NoteBoc then shows a predicted assignment and one of these
verdicts: **CONFIRMS**, **LIKELY**, **DOES NOT CONFIRM**, or **INCONCLUSIVE**. If you change the spectrum later,
choose **Re-run**.

NoteBoc checks ¹H and ¹³C spectra. It shows, exports, and lets you edit ¹⁹F and ³¹P spectra, but does not check them.

**You decide whether the verdict counts.** Until you review it, the verdict is a suggestion that only the NMR
tab shows, and the Reaction tab, the Route map, the Lab space, the exports, and Claude show "Not reviewed". To
review the verdict, choose **Accept**, or type an optional reason and choose **Reject**. A rejected verdict shows as
"Rejected" and does not count. To take back your decision, choose **Undo**. If a later check gives
a different verdict, you review it again.

**The verdict is a computational estimate, not proof of structure.** Predicted spectra can be wrong. If the
configuration was not tested, the verdict says so. Check the assignment yourself, and confirm the structure with your
other characterization data.

You can also work with the spectrum in these ways:

- **Adjust:** Drag across a signal to integrate it. Click to add a peak, and right-click to remove one. You can
  split, merge, and relabel multiplets, and for Bruker data, set the phase, baseline, and referencing. To undo all
  changes, choose **Reset**.
- **Compare:** Overlay earlier spectra of the product or starting material.
- **Share:** **Export…** saves the plot as an image or PDF. **Copy** copies the data string for a paper, such as
  "¹H NMR (500 MHz, CDCl₃) δ …".
- **Solvent peaks:** NoteBoc looks for solvents named in the entry's table or protocol, and for water and grease,
  at their shifts in the solvent of your spectrum.
  To have your workup and column solvents checked, name them in the protocol.
- **Diastereomers:** Signals doubled by a second diastereomer count toward the product, and NoteBoc estimates the
  dr.

## Routes, the Catalog, and past work

NoteBoc links each compound to the entries that made and used it:

- **Source:** Each starting material's **Source** cell links to the entry that made it. NoteBoc fills it in when
  only one entry made the compound. You can choose a failed run, but NoteBoc never fills one in. For a bought
  compound, choose **Not made in these notebooks**.
- **Route map** (Ctrl+3): Shows each step of a route with its runs, yields, and NMR verdicts.
- **Catalog** (Ctrl+2): Lists every compound you drew and the entries that use it.
- **Related tab:** Shows where a compound came from, the overall yield, other runs of the same reaction and how they
  differ, and similar reactions.

## Exporting

To export, choose **Entry ▸ Export…** (Ctrl+E), choose the open entry or its whole notebook, and then choose a format:

| Format | Contains |
|---|---|
| Excel | The entry table. For one entry, also sheets for its reagents and details. |
| PDF | Scheme, reagent table (with purity, notes, and sourcing), conditions, procedure, characterization, spectra, and every comment, including Claude's |
| CSV | A plain table |
| SDF | Every structure, with its entry, role, and amounts |
| ChemDraw | The entry's scheme, with its ID, date, title, yield, and characterization |
| Archive (.zip) | A folder per entry with its PDF (with every comment), Excel, ChemDraw, spectra, and attached files, and a sheet of every compound |

Edits to exported files do not come back into NoteBoc.

## Sharing notebooks with your lab

**Every member of your lab can read your whole notebook.** So can Claude, for members who connected it. Only you can
change your notebook.

The lab shares one OneDrive, SharePoint, Dropbox, or Google Drive folder. NoteBoc puts an encrypted copy of each
member's notebook in that folder, and only members can read it.

**Lab space** (Ctrl+L) lets you do the following:

- See every member's notebook, view-only, and when each member last synced. The date turns amber after two days.
- Search the lab by words, codes, or names with **Search the lab**, or by structure with **Draw…**.
- Copy a member's reaction, reagent table, and protocol into a new entry in your own notebook with
  **Use as template…**. A tag above the copied protocol credits the member and their entry, for example "Protocol
  from A. Smith (AS-03-017)". If that protocol was itself copied, the tag credits every author in order. You cannot
  edit or remove the tag.
- Share and fetch right away with **Sync now**.

### Set up a lab

The lab's admin sets it up:

1. Make an empty folder in OneDrive or another sync service, and share it with the members.
2. In NoteBoc, choose **Settings ▸ Lab ▸ Create a lab…**, pick the folder, and name the lab. When NoteBoc asks, save
   the **admin key backup** outside the lab folder, such as on a USB drive.
3. For each person, choose **Lab ▸ Members… ▸ Invite…** to make a single-use invite code. The code is shown once.
   Give it to the person yourself. To cancel an unused code, choose **Withdraw** beside it.
4. After your next sync, new members appear in **Members…**. Check with each member that their **Key fingerprint**
   matches yours. You can also add and remove admins and members in **Members…**. If you remove a member, also
   remove them from the shared folder.
5. If every admin leaves, anyone with the admin key backup and its password can take over by choosing
   **Members… ▸ Use admin key backup…**.

### Join a lab

1. Add the shared folder to your computer:
   - **OneDrive:** On the web, open **Shared**, right-click the folder, and choose **Add shortcut to My files**.
   - **Google Drive:** Choose **Add shortcut to Drive**.
   - **Dropbox:** Accept the invite.
2. In NoteBoc, choose **Settings ▸ Lab ▸ Join a lab…**, pick the folder, and type your invite code. NoteBoc then
   shares your notebook automatically.
3. To leave a lab, ask an admin to remove you.

To move to a new computer, choose **Restore from a lab folder…** at first start. Pick the folder and your name, type
your recovery code, and choose a password. Your notebook and attachments come back as you last synced them, and you
get a new recovery code.

Attachments over 512 MB and entries in your trash are not shared. If the sync app falls behind, NoteBoc shows the last
copy it has.

## Ask Claude about your notebook

After you connect Claude, you can ask questions such as *"Why did AB-03-017 give 31% when the last run gave 70%?"*
or *"Has anyone in the lab reduced an ester like this?"*. What Claude reads becomes part of your conversation, like an
attached file. Claude never receives your password.

### Connect Claude

1. In NoteBoc, choose **Settings ▸ Claude ▸ Connect to Claude Desktop**, and then choose **Connect**.
2. Quit Claude completely, and then open it again.

For Claude Code, **Settings ▸ Claude** shows a command to run once in a terminal. If Claude also has the
**chempane** connector, it draws the structures and schemes it gets from NoteBoc.

### What Claude can read

Claude can read your notebooks and entries, the entry you have open, the compound or step selected in the Catalog or
Route map, run comparisons, and similar reactions from you and your lab. Lab data is view-only and current as of
your last sync.

### What Claude can add

Claude can add nothing until you check **Allow Claude to add to my notebook** in **Settings ▸ Claude**. Then Claude
can add the following:

- Draft entries, such as a scaled-up copy of a run
- Catalog compounds
- NMR spectra
- Comments
- Files you name by their full location, such as `D:\Data\run3.pdf`

Everything Claude adds is marked with Claude's name, such as **Draft by Claude**. A draft gets a number when you
choose **Accept into notebook**. To remove a draft, choose **Discard…**.

### What Claude cannot do

Claude cannot change or delete anything already in your notebook, add to another member's notebook, or take files
from NoteBoc's data folder.

### Importing a folder named your own way

If your experiments are not named by code, such as `Exp 13 (NB6)`, dates, or sample numbers, or if they are in a
`.zip` file, Claude can rename them:

1. In the Claude app, choose NoteBoc's **import_experiment_folder** prompt, or ask Claude directly, and give the
   folder's full location. To copy the location on Windows, Shift+right-click the folder and choose **Copy as
   path**. On a Mac, Control-click the folder, hold Option, and choose **Copy as Pathname**.
2. Confirm the new codes. Claude copies the renamed files into a new folder named `<name> (for NoteBoc)`. Your
   folder is not changed.
3. Import the copy with **File ▸ Import notebook folder…**.

## Keyboard shortcuts

On a Mac, use ⌘ instead of Ctrl.

| Action | Keys | Action | Keys |
|---|---|---|---|
| New entry | Ctrl+N | Notebooks | Ctrl+1 |
| New notebook | Ctrl+Shift+N | Catalog | Ctrl+2 |
| New from previous | Ctrl+D | Route map | Ctrl+3 |
| Save now | Ctrl+S | Lab space | Ctrl+4 or Ctrl+L |
| Search | Ctrl+K | Import ChemDraw | Ctrl+I |
| Lock entry | Ctrl+Shift+L | Import notebook folder | Ctrl+Shift+I |
| Bench view | Ctrl+Shift+B | Export | Ctrl+E |
| Post a comment | Ctrl+Enter | Settings | Ctrl+, |

While you type in the protocol, Ctrl+I makes text italic.

## First start

The first time you open NoteBoc, it asks for your name, your initials, and a password:

- **Initials:** Your initials go into every ID, such as entry `SK-01-011`, notebook `SK-NB01`, and compound
  `SK-C0001`. You cannot change them later.
- **Recovery code:** NoteBoc shows it once. If you forget your password, the code is the only way back in, through
  **Forgot password?** on the sign-in screen. Keep it somewhere safe.
- **Stay signed in on this computer:** NoteBoc opens without asking for your password.

To change your password, make a new recovery code, or sign out, choose **File ▸ Profile…**.

The password protects your sign-in and your lab copies, not the notebook file. Protect the computer with a password
too.

If NoteBoc cannot read your profile, your notebooks are still intact. Move `identity.json` out of the
[data folder](#your-data), open NoteBoc, and set up your profile again.

## Your data

Your notebook stays on your computer. Copies leave it only if you join a lab or connect Claude. The update check
sends nothing about you or your notebook.

To see where your files are, choose **Help ▸ Where is my data?**:

| Folder | Windows | Mac |
|---|---|---|
| Data (notebooks, attachments, backups) | `%APPDATA%\NoteBoc` | `~/Library/Application Support/NoteBoc` |
| Exports | `Documents\NoteBoc Exports` | `Documents/NoteBoc Exports` |

- **To open the hidden data folder:** On Windows, paste `%APPDATA%\NoteBoc` into the File Explorer address bar. On a
  Mac, choose **Go ▸ Go to Folder…** in Finder and paste `~/Library/Application Support/NoteBoc`.
- **To move these folders:** Use **Settings**. The change takes effect at the next start, and existing files are not
  moved.
- **Do not put the data folder in OneDrive, Dropbox, or a similar folder.** Syncing can damage it while NoteBoc is
  open.
- **Error log:** When NoteBoc has an unexpected error, it writes the error to `logs/noteboc.log` in the data folder. The
  log says when and where in the program the error happened. It contains no text from your notebook, and NoteBoc does
  not send it anywhere. If you report a problem, you can attach this file.
- **To start fresh,** close NoteBoc and move the data folder elsewhere.

### Backups

NoteBoc backs up your notebooks once a day when you open it, before an update changes your notebook, and when you
choose **File ▸ Back up now**. Backups are in the data folder's `backups` folder. NoteBoc keeps the newest 30, and up
to 30 more that it made before an update changed your notebook. It deletes an older backup only after a new one passes
a check. Backups do not include attachments, so back up the `attachments` folder yourself.

To restore a backup, choose **File ▸ Restore a backup…**. NoteBoc closes your notebook, keeps a copy of it in a
`replaced-` folder in the data folder, and opens the backup. If your notebook is damaged or missing, NoteBoc offers the
same list of backups when it starts.

To restore a backup by hand, if NoteBoc does not start:

1. Quit NoteBoc, and quit Claude completely. Claude can keep the notebook file open.
2. In the data folder, make a new folder, such as `before-restore`. Move `eln.sqlite` into it. If you see
   `eln.sqlite-wal` or `eln.sqlite-shm`, move them into the same folder: left behind, they can damage the restored
   notebook.
3. Copy the backup from `backups` into the data folder and rename the copy `eln.sqlite`. If Windows shows the name as
   just `eln`, type only the part before the period.
4. Open NoteBoc. Keep the `before-restore` folder until you have checked your notebook.

Restoring a backup does not restore attachments. If you belong to a lab, NoteBoc asks before it publishes a notebook
that is older than the one you last published.

## Problems

- **"Windows protected your PC":** Choose **More info**, then **Run anyway**.
- **A Mac will not open NoteBoc, or says it is damaged:** See [Install](#install).
- **"NoteBoc is already open, or is still closing":** Only one NoteBoc opens at a time. Wait a moment, and then try
  again.
- **Anything else:** [Report a problem](../../issues). You need a free GitHub account. Describe what you did and what
  happened, and include the version from **Help ▸ About NoteBoc** (on a Mac, **NoteBoc ▸ About NoteBoc**).

## Credits and licenses

NoteBoc is not yet licensed for reuse (all rights reserved). It includes these programs and data, each under its
own license. To read all the licenses, choose **Help ▸ About NoteBoc** (on a Mac, **NoteBoc ▸ About NoteBoc**), and then
**Licenses**.

- **[Qt](https://www.qt.io)** 6.12, with PySide6 (LGPL-3.0, The Qt Company), for the windows. The structure editor
  runs in Qt WebEngine, which is based on Chromium.
- **[RDKit](https://www.rdkit.org)** 2026.9 (BSD), for reading, drawing, and calculating with structures.
- **[PyTorch](https://pytorch.org)** 2.15 (BSD), which runs the NMR shift predictor.
- **CSP5** 0.3.1 (MIT), the NMR shift predictor.
- **[Ketcher](https://github.com/epam/ketcher)** 3.21.0 (Apache-2.0, EPAM Systems), the structure editor,
  run with internet access blocked.
- **nmrcheck**, the author's own code, for the Bruker processing and a second shift predictor.
- **[OPSIN](https://github.com/dan2097/opsin)** 2.9.0 (MIT), for IUPAC names to structures, on a bundled Java
  runtime from `jdk4py` (OpenJDK, GPLv2 with the Classpath Exception).
- The **built-in nicknames**, collated from the author's ChemDraw nickname
  library; the ChemDraw files are not included.
- The **solvent impurity shifts**, from Fulmer et al., *Organometallics* 2010, 29, 2176
  ([doi:10.1021/om100106e](https://doi.org/10.1021/om100106e)), checked against the paper.
- **Python** 3.12 and other Python packages.
