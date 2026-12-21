# NoteBoc

<img src="https://raw.githubusercontent.com/kompella-sr/NoteBoc-releases/main/logo.png" width="96" alt="NoteBoc logo">

*Your data, Boc-protected.*

**[Download the latest version](../../releases/latest)** for Windows 11 or a Mac with an Apple chip. This
repository holds the downloads and this guide; NoteBoc's code is kept elsewhere.

The record of a single reaction tends to be scattered across a ChemDraw file, a stoichiometry table, a written
procedure and an NMR spectrum, each kept in a different place. NoteBoc is a lab notebook program for synthetic
chemists that keeps all four in one entry, where the NMR is checked against the product you expected. It imports
schemes from ChemDraw, compares runs of the same reaction, follows a compound along its route, and saves your work
as Excel, PDF or ChemDraw files; a lab can share its notebooks through a OneDrive or Dropbox folder that it already
uses. Claude can answer questions about your notebook once you connect it.

Your notebook is kept on your own computer. NoteBoc goes online only for the PubChem lookups that you request and
for a once-a-day check for a newer version, which you can turn off. Copies of your notebook leave your computer
only if you join a lab or connect Claude.

NoteBoc runs on Windows 11 and on Macs with an Apple chip (M1 or later) running macOS 14 or newer; older Intel Macs
are not supported.

## Install

1. Go to the [download page](../../releases/latest) and download the
   file for your computer:
   - **Windows:** `NoteBoc-<version>-setup.exe`
   - **Mac:** `NoteBoc-<version>-mac.dmg`
2. Install it:
   - **Windows:** double-click the downloaded file and follow the steps. Windows may show a blue box saying
     "Windows protected your PC", because NoteBoc is new and not yet registered with Microsoft; choose
     **More info**, then **Run anyway**.
   - **Mac:** double-click the downloaded file and drag NoteBoc into the Applications folder. The first time you
     open it, macOS stops it, because NoteBoc is not registered with Apple; open **System Settings ▸ Privacy &
     Security**, scroll down, and choose **Open Anyway**. (On macOS 14, you can instead right-click NoteBoc,
     choose **Open**, and then choose **Open** again.)
3. Open NoteBoc. To check which version you have, choose **Help ▸ About NoteBoc** (on a Mac,
   **NoteBoc ▸ About NoteBoc**).

**Updates.** Once a day, NoteBoc checks whether a newer version is out. When one is, a bar appears at the top of
the window; choose **Update now**, and NoteBoc downloads it, closes, installs it and opens again. Your notebooks
are not touched. Choose **Later** to be asked at the next check. **Help ▸ Check for updates…** checks right away,
and **Settings ▸ Updates** turns the daily check off. The check sends GitHub nothing about you or your notebook.
On a Mac, NoteBoc can update itself only if it is in a folder it may change, such as Applications; otherwise the
bar's **Download** button opens the download page.

**If a Mac says that NoteBoc "is damaged and can't be opened":** open the Terminal app (in Applications ▸
Utilities), paste this line, press Return, and open NoteBoc again:

```bash
xattr -dr com.apple.quarantine /Applications/NoteBoc.app
```

**To uninstall:** on Windows, choose **Settings ▸ Apps ▸ Installed apps ▸ NoteBoc ▸ Uninstall**; on a Mac, drag
NoteBoc from Applications to the Trash. In neither case are your notebooks deleted ([Your data](#your-data)).

## First start

NoteBoc asks for your name, your initials and a password.

- **Your initials go into every ID** and cannot be changed later. `SK-01-011`, for example, is entry 11 in
  notebook 1 of the person with the initials SK; notebooks are named like `SK-NB01`, and compounds like `SK-C0001`.
- **Recovery code.** NoteBoc then shows a recovery code, once. It is the only way back in if you forget your
  password (**Forgot password?** on the sign-in screen); accordingly, write it down or keep it in a password
  manager. Each time you use it, you receive a new one.
- **Stay signed in on this computer** lets NoteBoc open without asking for your password, using your computer's
  own password store. Leave it unchecked to type your password at every start.
- **File ▸ Profile…** shows your account, changes your password, makes a new recovery code, and signs you out.
- **What the password protects:** your sign-in, and the copies that you share with a lab. Your notebook itself is
  not locked with it; consequently, the computer itself should be protected with a password.
- **If NoteBoc cannot read your profile** (after a disk problem, for example), your notebooks are still intact:
  move the file `identity.json` out of the [data folder](#your-data), open NoteBoc, and set up your profile again.

## Everyday use

### Notebooks and entries

- **New notebook** (Ctrl+Shift+N) and **New entry** (Ctrl+N) do what their names suggest; **New from previous**
  (Ctrl+D) starts a copy of an earlier entry and links the two.
- **Saving happens by itself**: a few seconds after you stop typing, when you switch tabs or entries, and when you
  close NoteBoc. Ctrl+S saves immediately. A table cell is saved once you press Enter or Tab, or click elsewhere.
- **Comments.** Each entry has a **Comments** tab, in which you type a note and choose **Post** (or press
  Ctrl+Enter). A comment that you have not yet posted is kept, even if you close NoteBoc, and locked entries accept
  comments as well.
- **Drafts.** An entry that Claude suggests is marked **Draft** and has no number until you decide its fate:
  **Accept into notebook** gives it the next number, and **Discard…** removes it. Anything that Claude adds is
  labeled **Created by Claude**.
- **Units.** Amounts are shown in the unit that suits their size (µL, mL or L; µg, mg, g or kg; µmol, mmol or
  mol; µM, mM or M). You can type any unit, such as "250 uL", "250 µL" or "1.2 g", and a number typed on its own
  keeps the unit that the cell already shows. Excel, PDF and other exported files always use mmol, mg and mL.

### ChemDraw and structures

- **Import ChemDraw** (Ctrl+I) reads a `.cdxml` or `.cdx` file and makes one entry per reaction step, with the
  stoichiometry table filled in (including ChemDraw's own table, if you drew one). The ChemDraw file is kept with
  the entry; when NoteBoc does not recognize a name, it shows you the structure and asks you, once.
- **Import a whole folder of experiments** with **File ▸ Import notebook folder…** (Ctrl+Shift+I), which turns a
  folder of experiments into a notebook.
  - Name each experiment's folder or files with its code, such as `XY-6-013`; the experiments can be grouped in
    stage folders, such as `07 Cbz Aldehyde`.
  - Entries keep your numbers and their style (`XY-6-013`), and new entries continue from the last one.
  - Each experiment's ChemDraw file fills its reaction table, and a one-pot sequence drawn as several steps
    becomes one entry.
  - NMR data from the facility (Bruker zip files) and MestReNova ASM (.json) exports are added as spectra and
    checked; other files, `.mnova` files included, are attached.
  - A preview is shown first. Importing the same folder again adds only the new experiments, and NoteBoc never
    changes your folder.
- **Typing a structure.** In the table's **Structure** column, type a SMILES string, a nickname such as Cbz-Cl or
  Boc-Gly-OH, or a full IUPAC name; typing a nickname or an IUPAC name in the **Name** column fills in the
  structure as well. NoteBoc works out names without the internet.
- **Drawing a structure.** A structure editor is built in, and it also works without the internet.
  - **One structure:** double-click it in the scheme, or right-click its row and choose **Edit structure…**
    (**Draw structure…** if the row has none). **Apply** updates the structure, MW, formula and amounts, while
    the row keeps its name and its mmol. Groups such as OTBS, Boc or NHCbz are drawn out for you.
  - **The whole scheme:** choose **Edit scheme…** above the scheme, or double-click the scheme itself. Reactants
    are drawn to the left of the arrow, the product to the right, reagents above and solvents below. **Apply**
    then updates the table: unchanged structures keep their rows and amounts, deleted ones are removed, and new
    ones are added. Your ChemDraw file is not changed.
  - NoteBoc asks you before **Apply** removes a row.
  - Stereo labels (abs, rac, rel) are kept, and nothing changes until you choose **Apply**. Locked entries and
    other lab members' entries open view-only.
- **Nicknames.** NoteBoc has 516 ChemDraw nicknames built in (Boc, TBS, Cbz…), and **File ▸ Add nicknames…** adds
  your own ChemDraw nickname files; where a name appears in both, yours wins.
- **Common reagents and solvents.** About 65 are built in, such as LAH (2.0 M), THF, MeCN, DCM, Et₃N, TMSN₃,
  EDC·HCl and HATU, so that an import does not ask about them. Simple salts such as MnBr₂ or CuI are recognized
  from their formula. Any other name is asked once and remembered thereafter, and the built-in entries can be
  edited.
- **PubChem** (online, and only when you ask): during a ChemDraw import, right-click a name that NoteBoc does not
  recognize to look up its structure, or right-click a reagent row for its density, bp and mp. You choose which
  value to use.

### NMR

In the entry's **NMR** tab, choose **Add spectrum…** and pick one of two inputs:

- **The Bruker zip file** from the NMR facility. NoteBoc processes the raw FID itself (phase, baseline,
  referencing, peaks, multiplets and integrals); neither TopSpin nor MestReNova is needed.
- **A MestReNova export**, if you have already processed and integrated the spectrum yourself. In MestReNova 16 or
  later, choose **File ▸ Save As** and the **ASM (.json)** format. Your own integrals make the check stronger.

NoteBoc shows the spectrum, the multiplets, a predicted assignment and a verdict: **CONFIRMS**, **LIKELY**,
**DOES NOT CONFIRM** or **INCONCLUSIVE**. The verdict rests on a DP4 probability, which is the probability that you
made the expected product rather than something else that the reaction could have given. The shifts are predicted
on your computer, without the internet, and the first prediction takes a few seconds. You can override the verdict
and give a reason for doing so. ¹H and ¹³C are supported.

- **Adjusting the spectrum.** Drag across a signal to integrate it, or type a signal's number of protons to set
  the integral reference. Click to add a peak, and right-click to remove one; multiplets can be split, merged or
  relabeled. For data from the facility, the phase, the baseline and the shift reference can also be set. The
  verdict updates as you go, and **Reset** undoes all of your changes.
- **Comparing and sharing.** Earlier spectra of the product or the starting material can be shown on top
  (**Stack** spaces them apart). **Export…** saves the plot as an image or a PDF, and **Copy** copies the data
  string for a paper ("¹H NMR (500 MHz, CDCl₃) δ …").
- **Solvent and impurity peaks.** NoteBoc looks only for the solvents and reagents that the entry mentions: those
  in the reaction table, those named in the procedure (for example, "extracted with EtOAc, column in
  hexanes/EtOAc"), and water and grease. Accordingly, name your workup and column solvents in the procedure;
  without them, the common ones are assumed.
- **Diastereomers.** For a product with several stereocenters, a signal doubled by a second diastereomer is counted
  as the product's, and an estimated dr is given.

### Past work

The **Related** tab and the **Catalog** (Ctrl+K) show where a compound came from, the overall yield, other runs of
the same reaction and how they differ, similar reactions, and a map of connected entries.

### Saving files to share

Choose **File ▸ Export…** (Ctrl+E), then the open entry or its whole notebook, and then a format:

- **Excel** saves the notebook's entry table; a single entry adds sheets for its reagents and details.
- **PDF** lays out the scheme, reagent table, conditions, procedure, characterization and spectra, ready to print.
- **CSV** is a plain table that opens in Excel.
- **SDF** holds every structure, with its entry, role and amounts.
- **ChemDraw** draws the entry's scheme, with the entry ID and yield.

Exported files are copies; changes made in them do not come back into NoteBoc. If the file is open in another
program, close it there and try again.

### Keyboard shortcuts

On a Mac, use ⌘ instead of Ctrl.

| Action | Keys |
|---|---|
| New entry | Ctrl+N |
| New notebook | Ctrl+Shift+N |
| New from previous | Ctrl+D |
| Save now | Ctrl+S |
| Import ChemDraw | Ctrl+I |
| Import notebook folder | Ctrl+Shift+I |
| Export | Ctrl+E |
| Related and Catalog | Ctrl+K |
| Lab | Ctrl+L |
| Post a comment | Ctrl+Enter |

## Sharing notebooks with your lab

**When you join a lab, every member can read your whole notebook** (and so can Claude, for any member who has
connected it). Only you can change your own notebook.

There is no server to set up; the lab uses one shared folder in OneDrive, SharePoint, Dropbox or Google Drive.
NoteBoc puts an encrypted (scrambled) copy of each member's notebook there, which only lab members can open, and the
OneDrive (or Dropbox, or Google Drive) program on each computer keeps that folder the same everywhere. This is
called syncing.

**Lab** (on the toolbar, or Ctrl+L) shows everyone's notebooks, view-only, and when each member last shared. The
time turns amber after two days, which may mean that they have not worked since, or that their sync app is behind.
You can search the whole lab by words or by structure (type a SMILES string, or draw one with **Draw…**), and
**Sync now** shares your notebook and fetches everyone else's immediately.

### Setting up a lab (the lab's admin)

Whoever sets up the lab is its admin, and admins invite and remove members.

1. In the OneDrive folder on your computer (in File Explorer or Finder), make an empty folder, then right-click
   it and choose **Share** to share it with the lab members. Who can open it is controlled there, not in NoteBoc.
2. In NoteBoc, choose **Settings ▸ Lab ▸ Create a lab…**, pick that folder and name the lab. NoteBoc then asks you
   to save an **admin key backup**, with a password of its own; keep it somewhere outside the lab folder, such as
   a USB flash drive, because it lets someone take over as admin later.
3. Choose **Lab ▸ Members… ▸ Invite…** to make an invite code for each person. Each code is shown only once, so
   copy it before closing the window, and give it to its person yourself. A code works only once, and
   **Withdraw code** cancels it if it has not been used yet.
4. People who join appear in **Members…** at your next sync, each with a **Key fingerprint**; the new member sees
   theirs in **Lab ▸ Members…**. Read the fingerprints to each other and check that they match. **Members…** also
   offers **Make admin**, **Remove admin** and **Remove from lab…**. A removed member cannot read anything shared
   after the removal; remove them from the shared folder in OneDrive as well.
5. If every admin has left, someone with the admin key backup and its password can take over with
   **Members… ▸ Use admin key backup…**.

### Joining a lab (members)

1. Make the shared folder appear on your computer. In OneDrive on the web, open **Shared**, right-click the lab
   folder and choose **Add shortcut to My files**; in Google Drive, choose **Add shortcut to Drive**; in Dropbox,
   accept the invite.
2. In NoteBoc, choose **Settings ▸ Lab ▸ Join a lab…**, pick the folder and type your invite code.
3. From then on, NoteBoc shares your notebook by itself, at most once a minute after you make changes and again
   when you close it. If you are offline, it waits until the folder is back.
4. **On a new computer:** when NoteBoc first starts, choose **Restore from a lab folder…**, pick the folder and
   your name, type your recovery code and choose a password. Your notebook and attachments come back as you last
   shared them. You then receive a new recovery code, and the old one stops working; write the new one down.
5. **To leave a lab,** ask an admin to remove you.

**If OneDrive is behind or off,** NoteBoc says that a file is "not on this computer yet" and keeps showing the last
good copy until the file arrives. Attachments larger than 512 MB stay on your own computer and are not shared.

## Asking Claude about your notebook

Once connected, Claude can look things up in your notebook and your lab's, so you can ask questions such as
*"why did AB-03-017 give 31% when the last run gave 70%?"* or *"has anyone in the lab reduced an ester like this?"*
without copying anything in. Whatever Claude looks up becomes part of your conversation with Claude, as an attached
file would. NoteBoc sends nothing anywhere else, and Claude never receives your password.

### Connecting

You need the Claude desktop app, installed and signed in. In NoteBoc, choose **Settings ▸ Claude ▸ Connect to
Claude Desktop**, then quit the Claude app completely (closing its window may leave it running) and open it again.
NoteBoc keeps a copy of Claude's settings first and changes nothing else in them. (Programmers using Claude Code
will find, in **Settings ▸ Claude**, a command to run once in a terminal.)

If you also use the **chempane** chemistry-drawing connector in Claude, Claude draws the structures and schemes that
it receives from NoteBoc instead of writing them out as text.

### What Claude can read

Claude can read your notebooks and entries (reaction table, conditions, procedure, yields, NMR results,
attachments, comments and routes), the entry you have open at the moment, your compound catalog, run comparisons,
and similar reactions from you and your lab. Lab data is view-only and reflects your last sync.

### What Claude can add

Claude can add nothing until you check **Allow Claude to add to my notebook** in **Settings ▸ Claude**. Once the
box is checked, Claude can add draft entries (such as a scaled-up copy of an earlier run), compounds for the
catalog, NMR spectra, comments, and files that you name by their full location (for example, `D:\Data\run3.pdf`).
Everything it adds is labeled **Created by Claude** and appears in NoteBoc immediately, and a draft receives an
entry number only when you accept it. Uncheck the box to stop Claude from adding anything.

### Bringing in an experiments folder named your own way

The importer reads entry codes such as `XY-6-013`. If you name your experiments differently (`Exp 13 (NB6)`,
dates, sample numbers), or keep them all in one `.zip`, Claude can do the renaming in an ordinary chat. In the
Claude app, pick NoteBoc's **import_experiment_folder** prompt (or just ask) and give the folder's full location
(Windows: Shift+right-click the folder, **Copy as path**; Mac: Control-click it, hold Option, **Copy as Pathname**).
Claude reads the folder, shows you a table of old names and new codes to confirm, and copies the files under the
new names into a new folder beside yours, `<name> (for NoteBoc)`. Your own folder or zip is never changed. You then
import that copy with **File ▸ Import notebook folder…**. Two more prompts help along the way:
**map_entry_names** only proposes the codes, and **check_folder_for_import** says what the importer would do with
a folder and what to fix first.

### What Claude can never do

Claude can never change or delete anything already in your notebook, add to another member's notebook, or take
files from NoteBoc's own data folder (which holds your notebook and your sign-in details). NoteBoc itself enforces
these limits, regardless of what Claude requests.

## Your data

**Help ▸ Where is my data?** shows where NoteBoc keeps everything.

| Folder | Windows | Mac |
|---|---|---|
| Data | `%APPDATA%\NoteBoc` | `~/Library/Application Support/NoteBoc` |
| Exports | `Documents\NoteBoc Exports` | `Documents/NoteBoc Exports` |

The data folder holds your notebooks, attachments and backups; the exports folder is where **File ▸ Export…** saves
files unless you choose another location.

The data folder is hidden by default. To open it on Windows, paste `%APPDATA%\NoteBoc` into the File Explorer
address bar and press Enter; on a Mac, choose **Go ▸ Go to Folder…** in Finder and paste
`~/Library/Application Support/NoteBoc`.

- **Settings** (the gear icon, or **File ▸ Settings…**; on a Mac, **NoteBoc ▸ Settings…**) can change these
  folders. A change takes effect the next time you open NoteBoc, and existing files are not moved.
- **Do not put the data folder inside OneDrive, Dropbox or a similar folder**, because syncing can damage it while
  NoteBoc is open. (Sharing with a lab is different; it uses its own shared folder, made for this purpose.)
- **To start completely fresh**, close NoteBoc and move the data folder somewhere else.

### Backups

NoteBoc makes a full copy of your notebooks by itself:

- when you open it, if the last copy is more than a day old;
- the first time you open a new version of NoteBoc;
- whenever you choose **File ▸ Back up now**.

The copies are in the `backups` folder inside the data folder, named by date, and the newest 30 are kept.
Attachments are not in these copies; accordingly, back up the `attachments` folder in the same way that you back up
your other files.

**To go back to a backup:**

1. Close NoteBoc.
2. In the data folder, rename `eln.sqlite` to something like `eln-before-restore.sqlite`, to keep it.
3. Copy the backup you want from `backups` into the data folder, and rename it `eln.sqlite`.
4. Open NoteBoc.

Keep the `.sqlite` ending when you rename. If Windows shows the name as just `eln`, type only the part before the
period.

## Problems

- **Windows says "Windows protected your PC":** choose **More info**, then **Run anyway** (see
  [Install](#install)).
- **A Mac will not open NoteBoc, or says that it is damaged:** see [Install](#install).
- **Anything else:** [report a problem](../../issues) (a free GitHub account is needed) and describe what you did,
  what happened, and the version shown in **Help ▸ About NoteBoc**.

## Credits and licenses

NoteBoc itself is not yet licensed for reuse (all rights reserved). It includes the following free programs and
data, each under its own license:

- **CSP5** 0.3.1 (MIT), the NMR shift predictor.
- **[Ketcher](https://github.com/epam/ketcher)** 3.21.0 (Apache-2.0, EPAM Systems), the structure editor. It runs
  inside NoteBoc with internet access blocked.
- **nmrcheck**, the author's own code, supplies the Bruker processing and a second shift predictor.
- **[OPSIN](https://github.com/dan2097/opsin)** 2.9.0 (MIT) turns IUPAC names into structures, running on a
  bundled Java runtime from `jdk4py` (OpenJDK, GPLv2 with the Classpath Exception).
- The **built-in nicknames** were collated from the author's ChemDraw nickname library; the ChemDraw files
  themselves are not included.
- The **solvent impurity shifts** come from Fulmer et al., *Organometallics* 2010, 29, 2176
  ([doi:10.1021/om100106e](https://doi.org/10.1021/om100106e)), and were checked against the paper.
- Python packages, each under its own license.
