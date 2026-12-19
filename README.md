# Beckhoff TwinCAT 3 Git Template

Baseline `.gitignore` and `.gitattributes` for Beckhoff TwinCAT 3.1 (Build 4024 and 4026) projects: PLC, TwinCAT C++, TwinCAT HMI (TE2000) and TwinCAT Safety. The ignore rules start from Beckhoff's own [`.gitignore` example](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/14604066827.html).

## Quick start

1. Copy `.gitignore` and `.gitattributes` into the repository root (the folder with your `.sln`).
2. Adjust the optional parts of `.gitignore`:
   - **TwinCAT C++, TcCOM or shared TMC data types:** comment out `*.tmc`. Ignoring it is only valid for plain PLC projects.
   - **TwinCAT HMI:** uncomment the HMI block.
   - **Write Bookmarks to File (Build 4026):** uncomment `*.bookmarks` to keep bookmarks local.
   - **Library stored in `_Libraries/`:** uncomment the four `_Libraries/` lines and set the folder name.
   - **Archive exports (`*.tnzip`, `*.tpzip`, `*.tszip`):** uncomment to keep them out of Git.
3. Configure TcProjectCompare as diff and merge tool (below).

## What is tracked and why

- **`_Config/`** stays tracked. With Independent Project Files enabled, PLC, I/O, NC and Safety `.xti` files live there, and a clean clone does not load without them.
- **Safety files** (`.splcproj`, `.sal`, `.sds`, `TargetSystemConfig.xml`, Alias Device files) stay tracked. Infosys defines no Safety ignore patterns.
- **`*.sln`** stays tracked, as in Beckhoff's example. The [Project Files](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/406303499.html) table advises against tracking it when developers mix Visual Studio versions, because it stores a version tag. Add `*.sln` to `.gitignore` in that case.
- **Vision (TF7xxx)** needs no rules: images, camera streams and ML models are stored outside the project in `C:\Users\Public\TcVision\` by default.
- **No global `*.bin` or `*.zip` rules**, so binary project resources are never dropped by accident.

## `.gitattributes`

- `* -text` disables line-ending conversion, so files are stored exactly as TwinCAT writes them.
- `-merge` on TwinCAT, PLC and Safety XML files makes Git stop with a conflict instead of merging text. Beckhoff's [Merging TwinCAT PLC projects](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/409513611.html) warns that automatic merging can lose PLC objects.
- `binary` on `.library` and `.compiled-library` protects libraries that are tracked on purpose.

Beckhoff publishes no official `.gitattributes`; this file is a conservative baseline.

## TwinCAT project settings

From [Infosys Source Control](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/767894795.html):

- **Independent Project File:** `TwinCAT -> XAE Environment -> File settings`, enable **Enable Multiple Files** and restart the IDE. Sub-projects, I/O devices and NC axes are then saved as separate `.xti` files.
- **Keep Unrestored Link Info:** enable, so valid variable links survive a merge before the process image is recompiled.
- **Sort by name:** keep the default `TRUE` under [Write Options](https://infosys.beckhoff.com/content/1033/tc3_userinterface/18014403202147467.html) for deterministic order of methods, actions and properties.
- **Line IDs:** in Build 4024 keep **Separate Line IDs** enabled (written to the ignored `LineIDs.dbg`). In Build 4026 **Write Line IDs** defaults to `FALSE`.
- **TcProjectCompare:** in `TwinCAT -> TcProjectCompare`, open `Tools -> Configure User Tools...`, pick a merge tool for non-PLC files and click **Export Configuration -> Git** ([docs](https://infosys.beckhoff.com/content/1033/project_compare_tool/102572683.html)).
- **Close before pulling:** close the solution before fetching or pulling ([Best Practice](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/1242407947.html)).
- **Safety:** let one engineer edit a Safety project at a time and re-verify it after every pull.

## Verify on a real project

1. Clone into a clean folder, open the solution and run **Rebuild Solution**.
2. Confirm `_Config/` links, libraries and (if used) the Safety CRC and HMI load cleanly.
3. Open, build and close TwinCAT, then check that `git status` shows no build or IDE files.
4. Merge two branches that both change a `.TcPOU` and confirm Git reports a conflict.

---

Maintained by [neexo ApS](https://www.neexo.dk/en).

We develop PLC and motion control software in TwinCAT 3, integrate EtherCAT devices and test machine sequences during virtual commissioning.

[Explore our Beckhoff engineering services →](https://www.neexo.dk/en/beckhoff-twincat)
