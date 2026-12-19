# Beckhoff TwinCAT 3 Git Template

Clean, practical baseline `.gitignore` and `.gitattributes` files for Beckhoff TwinCAT 3.1 (Build 4024 and Build 4026) projects, covering PLC, TwinCAT C++, TwinCAT HMI (TE2000), and TwinCAT Safety.

## Quick start

1. Copy `.gitignore` and `.gitattributes` into the root of your TwinCAT repository (the folder containing your `.sln` or `.tsproj` file) **before** initializing or pushing the repository.
2. Review the commented optional sections in `.gitignore`:
   - If you use **TwinCAT C++, TcCOM modules, or shared TMC data types**, comment out `*.tmc` so the TMC file stays tracked.
   - If your solution includes a **TwinCAT HMI (TE2000 / TF2000)** project, uncomment the TwinCAT HMI block.
   - If you enable **Write Bookmarks to File** in TwinCAT 3.1 Build 4026 and want bookmarks kept local, uncomment `*.bookmarks`.
3. Configure **TcProjectCompare** as your Git diff and merge tool (see [TwinCAT project settings](#twincat-project-settings) below).
4. If you are adding `.gitattributes` to an existing repository, renormalize tracked files once and commit the change:
   ```bash
   git add --renormalize .
   git commit -m "Apply TwinCAT 3 .gitattributes"
   ```

## Covered versions and technologies

- **TwinCAT 3.1:** Build 4024 and Build 4026 (Visual Studio and TcXaeShell 64)
- **TwinCAT PLC & System:** `.tsproj`, `.plcproj`, `.xti` Independent Project Files under `_Config/`, and PLC XML objects (`.TcPOU`, `.TcGVL`, `.TcDUT`, `.TcIO`, `.TcTTO`, `.TcVis`, `.TcVMO`, `.TcGTLO`)
- **TwinCAT C++ & TcCOM:** Documented `*.tmc` handling and Visual Studio build folder exclusions
- **TwinCAT HMI (TE2000 / TF2000):** Optional section covering `.engineering_servers/`, `.hmiframework/`, `json-schema.org/`, `json.schemastore.org/`, `Packages/`, and `node_modules/`
- **TwinCAT Safety (TE9000 / TwinSAFE):** All Safety project files remain tracked by default and are protected from automatic text merging
- **TwinCAT Vision (TF7xxx):** Vision runtime data (File Source images, camera streams, PLC images/containers, and ML models) is stored outside the project folder under `C:\Users\Public\TcVision\` by default, so no Vision-specific ignore rules are required in the project repository

## TwinCAT project settings

Configure these official [Beckhoff Information System](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/767894795.html) settings to keep diffs clean and avoid merge damage:

- **Independent Project File:** Enable globally under `TwinCAT -> XAE Environment -> File settings` by turning on **Enable Multiple Files** (restart the IDE afterward). This stores sub-projects, I/O devices, and NC axes in separate `.xti` files under `_Config/` instead of a single monolithic `.tsproj`.
- **Keep Unrestored Link Info:** Enable so TwinCAT does not delete valid variable links when merging changes whose updated process image has not yet been recompiled.
- **Sort by name:** Keep enabled (default `TRUE` under [Write Options](https://infosys.beckhoff.com/content/1033/tc3_userinterface/18014403202147467.html)) so POU methods, actions, and properties are saved in deterministic alphabetical order.
- **Line IDs (Build 4024 vs. Build 4026):**
  - In **Build 4024**, keep **Separate Line IDs** enabled so Line IDs are stored in `LineIDs.dbg` (ignored by `.gitignore`) instead of polluting POU XML files.
  - In **Build 4026**, **Write Line IDs** defaults to `FALSE`, so new projects do not write Line IDs at all unless you turn it on (enabling **Separate Line IDs** in Build 4026 requires **Write Line IDs = TRUE**).
- **Write Bookmarks to File (Build 4026):** Defaults to `FALSE` (bookmarks stay in the ignored `.suo` file). If set to `TRUE`, TwinCAT creates a `.bookmarks` file in the project directory; uncomment `*.bookmarks` in `.gitignore` if you do not want bookmarks committed.
- **Configure TcProjectCompare for Git:** Open `TwinCAT -> TcProjectCompare`, go to `Tools -> Configure User Tools...`, select a default merge tool for non-PLC files, and click **Export Configuration -> Git** (see [TcProjectCompare source control configuration](https://infosys.beckhoff.com/content/1033/project_compare_tool/102572683.html)).
- **Disable automatic merging:** Beckhoff's [Merging TwinCAT PLC projects](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/409513611.html) documentation warns that automatic merging can cause loss of PLC objects (POUs, GVLs, etc.). This template's `.gitattributes` sets `-merge` on TwinCAT XML files so Git stops for explicit conflict resolution with `TcProjectCompare`.
- **Close before pulling:** Per Beckhoff's [Best Practice](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/1242407947.html) guidance, close the solution in TwinCAT before fetching or pulling changes from Git.

## Safety workflow

- **Track all Safety files by default:** Beckhoff's official Source Control documentation does not define Safety-specific ignore patterns. Keep `.splcproj`, `.sal`, `.sds`, `TargetSystemConfig.xml`, and all Alias Device files under version control so CRC verification and project reload remain intact.
- **Never auto-merge Safety files:** `.gitattributes` sets `-merge` on `.splcproj`, `.sal`, and `.sds`. Coordinate work so only one engineer edits a Safety project at a time, and always re-verify the Safety project after pulling changes.

## Key rules and common pitfalls

- **Never ignore `_Config/`:** When **Independent Project File** is enabled, TwinCAT stores PLC, I/O, NC, and Safety `.xti` files inside `_Config/`. Ignoring `_Config/` breaks project loading on clean clones.
- **`*.tmc` in C++ and shared-type projects:** Ignoring `*.tmc` is only valid for plain PLC projects where the TMC file is regenerated on compile. For TwinCAT C++, TcCOM modules, or shared TMC data types, comment out `*.tmc` in `.gitignore` and track it.
- **`*.sln` across Visual Studio versions:** Beckhoff's [Project Files](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/406303499.html) table marks `.sln` as not recommended for source control when developers mix different Visual Studio versions, because `.sln` stores a VS version tag. This template keeps `.sln` tracked by default (matching Beckhoff's own [`.gitignore` example](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/14604066827.html)) since most teams standardize on one Visual Studio or TcXaeShell version. Add `*.sln` to `.gitignore` if your team mixes IDE versions.
- **Custom or third-party libraries in `_Libraries/`:** `_Libraries/` is ignored by default. If your repository intentionally stores a custom or third-party library under `_Libraries/`, re-include that specific folder using the negation lines in `.gitignore`.
- **`* -text` in `.gitattributes`:** Preserves original line endings across TwinCAT XML, Visual Studio, and binary files without Git CRLF/LF conversion surprises. Beckhoff does not publish an official `.gitattributes` file; the included file is a conservative Git baseline aligned with Beckhoff's merge guidance.
- **No global `*.bin` or `*.zip` rules:** Avoids accidentally excluding binary assets, Safety files, or packaged project resources.

## Verification checklist

Before adopting this template as your team standard, run through these checks on a real TwinCAT 3.1 (Build 4024 or 4026) project:

1. Clone the repository into a clean folder on a second workstation or workspace.
2. Open the solution in Visual Studio / TcXaeShell and run **Rebuild Solution**.
3. Confirm PLC, I/O, and NC links under `_Config/` load cleanly without missing `.xti` or library errors.
4. If the project includes TwinCAT Safety, verify the Safety project and confirm CRC consistency.
5. If the project includes TwinCAT HMI (TE2000), confirm NuGet packages restore from `packages.config` and the HMI builds and opens in LiveView.
6. Run `git status` after opening, building, and closing TwinCAT to confirm no untracked build, temp, or IDE files appear.
7. Test a branch merge where both branches modify a `.TcPOU` or `.plcproj` file to confirm Git stops with a conflict instead of silently auto-merging.

---

Maintained by [neexo ApS](https://www.neexo.dk/en).
