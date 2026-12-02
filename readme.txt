DiskInfo 1.9.3 - Lister plugin for Total Commander (32 and 64 bit)
=================================================================

Detailed disk information plus a DirSizeCalc-style space analyzer with an
interactive treemap. Languages: English, Russian, Ukrainian.

TABS
  Volume      label, serial, file system, GUID, mount points, cluster size,
              free space (quota aware), NTFS internals ($MFT), FS feature flags
  Device      vendor, model, firmware, bus, SSD or HDD, TRIM, logical/physical
              sector (512n/512e/4Kn), write cache, GPT/MBR, partition alignment
              (partition table needs administrator rights); drive health with a
              verdict: NVMe health log or SMART of SATA drives
  Duplicates  duplicate files in the folder (see CHANGES, 1.3)
  Git         only in a git work tree with git.exe found: status, sizes, history, commit graph
  All drives  cards for every drive letter with usage bars; click to inspect
  Analysis    background scan of a folder or whole drive:
              - interactive treemap, click a folder to drill down
              - folder contents with sizes, percentages, file counts
              - file types, heaviest extensions
              - files by age (last modified) and by size
              - the folder list shows sub-folders and the files of the open folder (sorted by size
                or by name); click a folder to enter it, a file to copy its path, Delete moves the
                row under the mouse to the Recycle Bin
              - file mask filter (*.jpg;*.png, or "all but")
              - the folder is watched: a banner and the Refresh button (R) when it changes
                (AutoUpdate=1 rescans by itself)
              - 30 largest files (click copies the path)
              - copy the folder table to the clipboard (TSV, for Excel)

USAGE
  Ctrl+Q (Quick View) on a folder - analysis starts automatically.
  F3 on any file - then press 4 / pick the plugin to inspect that file's drive.
  Keys: V graphic/text view, S scan folder, A scan whole drive, U find duplicates, Z save snapshot,
        H HTML report, Shift+H Markdown report, D size on disk, X stop,
        K treemap on/off, O sort by size/name/type/date, M file filter, Delete to the Recycle Bin, W / Ctrl+click = other TC panel, E = Everything on/off (also in the status bar), Backspace or the mouse Back button = up (above the scanned folder too), Ctrl+wheel / Ctrl+plus/minus, Ctrl+Num 0 = zoom, right click = context menu (all actions, keys shown),
        Ctrl+E copy table, Ctrl+C copy tab, T theme, G language, R rescan after a change,
        Left/Right/Tab switch tabs.

INSTALL
  Open this zip in Total Commander (Enter) and confirm - TC installs it.
  Or: Configuration > Options > Plugins > Lister plugins (WLX) > Add, pick
  DiskInfo.wlx64.
  To make it open on folders in Quick View, set its detect string to
      EXT=""
  and keep it above other plugins that also use EXT="" (e.g. VisualDirSize).
  The plugin refuses plain files unless you force it (F3, then key 4), so
  other plugins still get them.

TEXT VIEW
  Press V (or set View=text in DiskInfo.ini): the same tabs as monospace
  console-style text with block progress bars; click a folder row to drill down.

LANGUAGE
  By default follows the Windows UI language (other -> English). To fix it,
  copy DiskInfo.ini.example to DiskInfo.ini next to the plugin and set
  Language=auto|uk|ru|en. In the viewer the G key cycles languages.

SETTINGS
  DiskInfo.ini (next to the plugin; see DiskInfo.ini.example): Language=auto|uk|ru|en,
  View=graphic|text, Theme=auto|dark|light, SizeOnDisk=0|1, Exclude=name1;name2,
  Sort=size|name|type|date, Filter=*.jpg;*.png, FilterExclude=0|1, AutoUpdate=0|1,
  Hints=1|0, Treemap=1|0, Everything=0|1, EverythingInstance=, ShowFiles=1|0, Zoom=100..300, Font=, FontMono=, RightClick=menu|up,
  SnapshotDir=, ReportDir= (e.g. %TEMP%\DiskInfo-snapshots), FilesToo=1|0 (0 = folders only),
  SmartCheck=0|1 (1 = a warning in the tab bar when the drive is not healthy),
  GitActions=1|0 (0 = the menu of the Git tab only reads).
  The keys G, V, T, D, I, K, E, the sort menu and the view switch save the choice there; the
  file is read on every open.

CHANGES
  1.9.3
  [-] "Files: on/off" (status bar, menu) did nothing in some cases: it switches directly now.
  [~] Git tab, text view: the history list is aligned in columns.
  1.9.2
  [+] ShowFiles=0 (status bar "Files: on/off" or the right-click menu): the list shows folders only.
  [+] EverythingInstance=name: an Everything started with -instance name (it was not found before).
  1.9.1
  [+] Git tab: the changed / staged / new files are listed; the commit graph in the text view too.
  [+] Git tab: right-click menu - add / unstage a file, add it to .gitignore or .git/info/exclude,
      copy, Explorer, open a commit on GitHub. Nothing destructive. GitActions=0: read-only items.
  [~] Git tab: the history list adds up all versions of a file.
  1.9
  [+] Git tab (only in a git work tree when git.exe is found): branch, upstream, origin,
      changed / staged / untracked files; sizes of .git, packs, LFS and ignored files (what
      git clean -X would remove); what takes the space in the history (all versions of a file);
      a commit graph of all branches (graphic view; a click copies the hash; R refreshes).
  [-] Duplicates: the TSV heading said "Zath" instead of "Path".
  1.8.1
  [-] SATA SMART: C7 (UDMA CRC, a life-time counter) no longer makes the verdict and the
      SmartCheck warning; the Device tab still shows the number.
  1.8
  [+] Device tab: SMART of SATA drives without admin rights (failure prediction, bad sectors,
      CRC errors, hours) and a verdict line for SATA and NVMe drives.
  [+] SmartCheck=1 (or the right-click menu): a warning in the tab bar when the drive is not
      healthy; a click opens the Device tab. Thanks, Galizza.
  1.7.1
  [~] RightClick=up: a right press held for half a second opens the menu; a short click goes up.
  [~] Every folder tile can be entered (also without sub-folders); tiles have a minimum size.
  [~] Graphic view: size, percent and file count stand in aligned columns.
  1.7
  [+] Zoom: Ctrl+wheel, Ctrl+plus/minus, Ctrl+Num 0, menu "Zoom", Zoom= in the ini.
  [+] Font= and FontMono= in the ini.
  [+] Mouse Back button = up; RightClick=up makes the right button go up (Shift+right click = menu).
  [+] SnapshotDir= and ReportDir= (environment variables allowed).
  [+] FilesToo=0: open only on folders.
  [+] Right-click menu: "Open DiskInfo.ini".

  1.6
  [+] Everything=1 (key E, menu "Use Everything"): the scan comes from the Everything index (1.4/1.5);
      off by default; folders excluded in Everything are missing; without Everything the disk is read.
  [+] "Show in the other TC panel" on Ctrl+click and key W (row under the mouse).
  [~] Up goes on above the scanned folder (scans the parent), up to the drive root.

  1.5.2
  [~] Text view: the folder list has column headings (Name, %, Size, Files/date); click = sort.
  [~] A second click on "Name" sorts by type, in both views.
  [~] Status bar: when the scan ended and how long it took, instead of the sorting.

  1.5.1
  [~] Analysis tab: one compact toolbar instead of a title, big buttons and the path twice.
  [~] Folder list is a table: Name, Files, Modified, Size, % with headings (click = sort), icons.
  [~] Statistics bars in one colour.
  [!] Language: key G (L never reached the plugin in a Lister window).
  [!] Rescan after a change: key R or a click on the banner (F5 opened Lister's search).

  1.5
  [+] Right-click menu: "Show in the other TC panel" (folder, or cursor on the file).
  [+] Largest files: the same right-click menu as the folder list; Delete works on them.
  [+] Treemap can be switched off: key K, menu item "Map (treemap)", Treemap=0 in the ini.
  [~] Snapshot hint names key Z (it still said P).

  1.4.9
  [+] Version information in the DLLs (Properties > Details), for plugin managers.
  [+] Smooth (anti-aliased) shapes: donut chart, rounded bars, buttons, tiles, the (i) icon (GDI+).

  1.4.8
  [+] The status bar is on every tab; the graphic / text switch moved there from the tab bar.
  [+] Hints can be folded: the (i) icon at the top right or key I; Hints= in the ini.
  [~] The Up button sits next to the map and is greyed at the top level instead of disappearing.
  [~] List heading "Folder contents: sort by size" with a triangle that opens the sort menu.
  [-] Fixed: a click on the status bar went through to the list row scrolled under it.

  1.4.7
  [+] Text view: the folder list uses the same aligned columns as the tables below it (percent, size, files or
      date); the name column follows the window width in all tables.

  1.4.6
  [+] The scrollbar is drawn by the plugin: a thin rounded thumb in the theme colours (drag it, click the empty
      part to page; wheel and keys as before).
  [+] The right-click menu and the filter dialog use the theme colours too; the system frame around the menu is repainted.
  [-] The "Settings: <path>" item is removed from the right-click menu.

  1.4.5
  [+] Theme=auto (new default): the plugin follows Total Commander and takes the colours of its colour scheme
      (background, text, second background; [Colors] or [ColorsDark], also redirected to View\colors*.ini).
      Without a scheme colour it is dark or light by DarkMode= of wincmd.ini. Theme=dark and Theme=light
      work as before; key T sets one of them.

  1.4.4
  [+] Folders in the list are shown in brackets like in Total Commander: [folder]; files without.
  [~] On the [..] row of the panel the analysis shows the open folder, not its parent.
  [~] Any folder in the list can be opened (also those without sub-folders: their files are shown).

  1.4.3
  [+] The right-click menu ends with "Settings: <path>\DiskInfo.ini" - the ini file that is really used
      (the one next to the plugin DLL); a click shows it in Explorer.

  1.4.2
  [~] The status bar is flat like Total Commander's: scan statistics (files, folders, size) on the
      left, sorting on the right; the filter is shown there only while it is active.
  [+] Sorting by type and by date (key O or a click in the status bar): size, name, type, date.
  [-] The "files / folders only" switch (key F, ShowFiles=) is gone: files are always listed.
      Average file, depth and scan time are no longer shown in the statistics.

  1.4.1
  [~] Keys: N and P are taken by Total Commander's Lister (next/previous file), so the folder-list
      sorting is now O and the snapshot is Z.
  [~] Analysis tab: one row of buttons; Filter, "files and folders" and sorting moved to a status bar
      at the bottom; reports, snapshot and "copy table" are in the right-click menu.
  [~] The checkbox of the dark filter dialog is drawn in the dark theme (its text was dark grey).
  [~] The "Up" button is shown only when there is a level above the open folder.

  1.4
  [+] Replaces DirSizeCalc Charts and VisualDirSize (the DirSizeCalc column plugin, WDX, is a
      different thing and stays).
  [+] The folder list shows the files of the open folder too, not only sub-folders; sorting by
      size or by name (key O); empty folders are marked.
  [+] Delete moves the row under the mouse (folder or file) to the Recycle Bin, then rescans.
  [+] File mask filter (key M / Filter button, Filter= in the ini): only matching files are counted,
      or everything except them (FilterExclude=1). Masks use * and ?, no regular expressions.
  [+] The scanned folder is watched: a banner and a Refresh button (F5) when it changes;
      AutoUpdate=1 rescans by itself. The open sub-folder stays open after a rescan.
  [+] Markdown report (Shift+H / "MD report" button) and TXT report (button) next to the HTML one.
  [+] Right click opens a context menu with all actions and their keys (it used to go up; Backspace still does).
  [~] The context menu and the filter dialog follow the dark theme.
  [~] Buttons wrap onto a second row in a narrow window.
  1.3
  [+] Duplicates tab (key U): files of equal size, then equal first 64 KB, then equal 64-bit
      hash of the whole file; groups sorted by wasted space, "Copy list" gives a TSV for Excel;
      Shift+click on a path shows the file in Explorer. DupMinKB=1024 in the ini is the smallest
      file looked at. Files are not compared byte by byte; symlinks and cloud-only files are skipped.
  [+] Snapshots: key Z / "Save snapshot" stores folder sizes (DiskInfo-snapshots next to the plugin);
      the next scan of that folder shows what grew, shrank, appeared or vanished.
  [+] HTML report: key H / "HTML report" (DiskInfo-reports next to the plugin), opens in the browser.
  [+] Device tab: drive health - temperature (any drive) and the NVMe health log (wear, power-on
      hours, data written/read, unsafe shutdowns, media errors).
  [+] Key D: sizes as "size on disk" (rounded up to the cluster), rescans; SizeOnDisk=1 in the ini.
  [+] Exclude=.git;node_modules in the ini: those folder names are skipped by the scan.
  [+] Shift+click on a path in "Largest files" shows the file in Explorer.
  [~] Dark scrollbar in the dark theme.
  1.2
  [+] Volume tab: the drive name assigned in Total Commander ([DriveHints] in wincmd.ini)
      is shown in the header and in the "Label" row ("SYSTEM (assigned in TC)", with the
      system label too when it differs).
  [+] Network drives: the name of the shared folder (as in "net use") is shown as the
      drive name on the Volume and All drives tabs.
  [+] Hand cursor over everything that is clickable (tabs, Text/Graphics, Up, Copy table,
      drive cards, folder rows and tiles, largest files).
  [+] The row of the "Largest files" list under the mouse gets its path underlined.
  1.1.2
  [~] The Text/Graphics button saves the choice to DiskInfo.ini as well.
  1.1.1
  [+] Theme=dark|light in DiskInfo.ini.
  [~] Keys V, T and L save View, Theme and Language to DiskInfo.ini (before, they were
      only kept in memory); the ini is read on every open, so manual edits apply at once.
  1.1
  [+] Text (console-style) view, key V.
  1.0
  [+] First release.

NOTES
  - Only system DLLs are used (kernel32, user32, gdi32, mpr, msvcrt).
  - Sizes are logical file sizes (not size on disk). Symlinks and junctions
    are not followed.
  - Closed source; downloads and issues: https://github.com/sergiokapone/tc-diskinfo. Freeware.
