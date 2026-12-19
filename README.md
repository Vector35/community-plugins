# Binary Ninja Plugins

> [!WARNING]
> THIS REPOSITORY IS DEPRECATED. SEE <a href='https://extensions.binary.ninja'>https://extensions.binary.ninja</a> for the current list. This repo is maintained only for older versions of Binary Ninja (5.1 and older) as a best-effort attempt, support is not guaranteed.

| Name|Author|Description|Last Updated|Type|API|License |
| ----|------|-----------|------------|----|---|------- |
| [0CD](https://github.com/0xb0bb/0CD)|b0bb|Quality of life utilities for obsessive compulsive CTF enthusiasts.|2022-02-17|helper|python3|MIT |
| [Add GoReSym Info](https://github.com/xusheng6/binja-GoReSym)|Xusheng|Add information recovered by tool GoReSym into the binary view|2024-07-18|helper|python3|MIT |
| [Add XFG Xref](https://github.com/xusheng6/add-xfg-xref)|Xusheng|Add xref from caller to callee based on XFG hashes|2023-06-11|helper|python3|MIT |
| [AMD-SP/PSP Loader](https://github.com/dayzerosec/AMD-SP-Loader)|dayzerosec|Loader for AMD-SP or PSP firmware binaries.|2023-01-29|binaryview|python3|MIT |
| [Annotate Functions](https://github.com/bkerler/annotate)|B.Kerler with code from John Levy and @carstein|A plugin that annotates function arguments.|2019-07-09|binaryview|python2, python3|MIT |
| [Anti-Analysis Seeker](https://github.com/y637F9QQ2x/anti-analysis-seeker)|Kazuma Matsumoto|Detect anti-debug, anti-VM and anti-sandbox checks|2026-12-14|helper|python3|MIT |
| [API Typer](https://github.com/y637F9QQ2x/api-typer)|Kazuma Matsumoto|Name and type runtime-resolved APIs automatically|2026-12-14|helper|python3|MIT |
| [Apple Blocks](https://github.com/droe/binja-blocks)|Daniel Roethlisberger|Annotation of Apple libclosure blocks.|2026-08-30|helper|python3|MIT |
| [ar (.a) archive container transform](https://github.com/ArcaneNibble/binja-ar)|ArcaneNibble|Plugin for ar (.a) archives of object files|2025-12-21|binaryview|python3|BSD-0-clause |
| [arborist](https://github.com/9hozt/arborist)|ghozt|Binary Ninja plugin that rebuilds a plausible source tree from the __FILE__ path strings passed to a logging or assert function.|2026-10-06|helper|python3|MIT |
| [Ariadne](https://github.com/seeinglogic/ariadne)|Mark Griffin (@seeinglogic)|Browser-based interactive graph for viewing callgraph, static analysis, and coverage information|2025-02-15|helper, ui|python3|MIT |
| [Author Devkit](https://github.com/y637F9QQ2x/plugin-devkit)|Kazuma Matsumoto|Lints plugin.json and READMEs, checks releases, scaffolds tested plugins|2026-12-15|helper|python3|MIT |
| [Auto Enum](https://github.com/junron/auto-enum)|Lam Jun Rong|Automatically set enums for standard functions|2025-01-16|helper|python3|MIT |
| [Auto Utils](https://github.com/404d/autoutils)|404'd|Various auto analysis utilities|2020-12-12|helper|python3|MIT |
| [Autosave](https://github.com/y637F9QQ2x/autosave)|Kazuma Matsumoto|Periodic database autosave with rolling backups|2026-12-14|helper|python3|MIT |
| [Banjo](https://github.com/ivision-research/banjo)|Austin Ralls|Adds support for Android Dex files|2024-04-26|architecture, binaryview|python3|MIT |
| [BD Viewer](https://github.com/PistonMiner/binaryninja-bindiff-viewer)|Linus S. (aka PistonMiner)|View BinDiff results and port symbols|2022-07-26|helper, ui|python3|MIT |
| [Binary Ninja Ollama](https://github.com/ahaggard2013/binaryninja-ollama)|Austin Haggard|Binary Ninja Ollama integrates with your own locally hosted ollama server to rename functions and variables with AI|2024-10-09|architecture, binaryview, core, helper, ui|python3|MIT |
| [Binary Ninja Type Manager](https://github.com/Ayrx/binja-typemanager)|Terry Chia|Manage custom type libraries.|2021-01-30|helper|python3|MIT |
| [Binary Ninja Wrapped](https://github.com/psifertex/bnwrap)|Jordan Wiens|Shows statistics about your Binary Ninja usage. Also includes a 'Time Wasted Debugging' timer widget for the status bar (disabled by default, enable in settings).|2026-07-09|ui|python3|MIT |
| [BinAssist](https://github.com/jtang613/BinAssist)|Jason Tang|A plugin that provides LLM helpers to explain code and assist in RE.|2026-12-06|helper, ui|python3|MIT |
| [BinAssistMCP](https://github.com/jtang613/BinAssistMCP)|Jason Tang|Comprehensive MCP server for Binary Ninja with dual transport support (SSE and STDIO)|2026-08-31|binaryview, helper, ui|python3|MIT |
| [binja delink](https://github.com/alecnunn/binja_delink)|Alec Nunn|Plugin that splits up PEs and ELFs into individual object files per-function|2026-09-23|helper|python3|Unlicense |
| [Binja Diff](https://github.com/matteyeux/binja-diff/)|matteyeux|A Binary Ninja plugin for side-by-side binary diffing, powered by QBinDiff.|2026-08-18|analysis, helper|python3|Apache 2.0 |
| [Binja IPython console](https://github.com/skr0x1c0/ipybinja)|skr0x1c0|IPython console widget for Binary Ninja|2022-12-12|binaryview, core, helper, ui|python3|MIT |
| [Binja Missing Link](https://github.com/FFRI/binja-missinglink)|Koh M. Nakagawa|Binary Ninja plugin that fills missing indirect branch information|2025-10-20|core, helper|python3|Apache version 2.0 |
| [Binja Snapshot Manager](https://github.com/d0mnik/binja_snapshot_manager)|d0minik|Binary Ninja plugin to take and manage database snapshots|2024-10-30|helper|python3|AGPL-3.0 |
| [Binja WASM](https://github.com/SecondNewtonLaw/binja_wasm)|SecondNewtonLaw|Adds WASM as a valid architecture to Binary Ninja including lifting|2026-10-29|architecture, binaryview||MIT |
| [binja-doc-lookup](https://github.com/riskydissonance/binja-doc-lookup)|riskydissonance|Lookup documentation for the selected token|2024-06-20|helper, ui|python3|MIT |
| [binja-ps3](https://github.com/valters-tomsons/bninja-ps3)|faith|Playstation 3 ELF loader|2026-02-01|binaryview|python3|MIT |
| [binja-win-docs](https://github.com/matteyeux/binja-win-docs)|matteyeux|Binary Ninja plugin to display the documentation of a Windows function in a sidebar widget.|2024-04-11|helper, ui|python3|Apache-2.0 |
| [binja_sigmaker](https://github.com/apekros/binja_sigmaker)|apekros and Alex3434|Generate and find signatures.|2023-01-29|architecture, binaryview, core, ui|python3|MIT |
| [BinjaExportTox64dbg](https://github.com/moval0x1/BinjaExportTox64dbg)|moval0x1|Export notations from Binja to x64dbg|2024-02-20|binaryview|python3|MIT |
| [binjaextras](https://github.com/xorhex/binjaextras)|xorhex|Various features to make windows malware analysis easier.|2026-04-08|helper|python3|MIT |
| [BinjaString](https://github.com/jdefrancesco/BinjaString)|Joey DeFrancesco|Helper plugin for finding strings that are more likely to matter during reverse engineering.|2026-08-18|helper|python3|MIT |
| [BinSync](https://github.com/binsync/binsync)|BinSync Team|Adds support for cross-decompiler collab in the BinSync supported decompilers.|2026-06-07|sync|python3|BSD 2-clause |
| [Binwalk](https://github.com/kevinmuoz/binwalk-reversing-plugin)|kevinmuoz|This plugin integrates a modern Rust-based version of Binwalk into reversing workflow. It is designed to identify and extract files or data embedded within other binaries, with a focus on firmware analysis.|2026-02-21|helper|python3|Apache 2.0 |
| [BinYars](https://github.com/xorhex/BinYars-SideWidget)|xorhex|BinYars provides YARA-X scanning ability and a rule editor.  When running commerical or higher Binary Ninja edition, it can sort files in the project view.|2026-04-14|helper|python3, rust|MIT |
| [Blackfin Architecture Plugin](https://github.com/0bs3n/arch-blackfin)|sen|A Binary Ninja architecture plugin for the AD Blackfin architecture|2022-05-28|architecture|python3|GPL-3.0 |
| [BN Inspectors](https://github.com/CouleeApps/bn_inspectors)|Glenn Smith|Sidebar inspectors for debugging Binary Ninja itself|2025-01-02|helper, ui|python3|MIT |
| [BN KConfig Recover](https://github.com/zznop/bn-kconfig-recover)|Brandon Miller|Recover Linux kernel build configurations|2022-01-14|helper|python3|MIT |
| [bn-ebpf-solana](https://github.com/otter-sec/bn-ebpf-solana)|OtterSec LLC|An architecture/binaryview plugin for Solana EBPF.|2026-11-04|architecture, binaryview|python3|MIT |
| [bn-pwndbg-sync](https://github.com/nyxFault/bn-pwndbg-sync)|nyxFault|XML-RPC bridge for pwndbg/GDB live BN analysis|2026-04-20|helper|python3|MIT |
| [bn-riscv](https://github.com/uni-due-syssec/bn-riscv)|Katharina Utz|RISC-V architecture plugin.|2021-01-18|architecture|python2, python3|Apache-2.0 |
| [bn-riscy-business](https://github.com/eybisi/bn-riscy-business)|Ahmet Bilal Can|RISC-V architecture plugin to load encrypted Riscy-Business binaries.|2025-05-21|architecture|python2, python3|Apache-2.0 |
| [bncov](https://github.com/ForAllSecure/bncov)|Mark Griffin|Scriptable code coverage analysis and visualization plugin|2023-02-15|helper|python3|MIT |
| [BNHook](https://github.com/jeffli678/bnhook)|Grant Orndorff|Insert custom hooks|2021-03-29|core, ui|python2, python3|MIT |
| [bnida](https://github.com/zznop/bnida)|zznop|Transfer analysis data between Binary Ninja and IDA|2024-02-15|sync|python3|MIT |
| [BNIL Instruction Graph](https://github.com/withzombies/bnil-graph)|Ryan Stortz (@withzombies)|A plugin to graph BNIL instruction trees|2023-07-19|ui|python2, python3|Apache-2.0 |
| [bntextviews](https://github.com/0cyn/bntextviews)|0cyn|.md and .json viewer|2026-09-26|binaryview, ui|python3|0cyn |
| [Boilerplate Hider](https://github.com/y637F9QQ2x/boilerplate-hider)|Kazuma Matsumoto|Hide stack-cookie, canary, CFG-check and stack-probe lines in HLIL|2026-12-14|helper|python3|MIT |
| [Byte Atlas](https://github.com/y637F9QQ2x/byte-atlas)|Kazuma Matsumoto|Hilbert curve and entropy binary visualization|2026-12-14|helper|python3|MIT |
| [Call Paths](https://github.com/y637F9QQ2x/call-paths)|Kazuma Matsumoto|Finds bounded call paths between functions|2026-12-14|helper|python3|MIT |
| [Call Shellcode](https://github.com/lwerdna/call_shellcode)|lwerdna|Add "call shellcode" menu option which executes highlighted bytes.|2021-04-03|helper|python2, python3|Unlicense |
| [Callgraph](https://github.com/psifertex/callgraph)|Josh Watson / Jordan Wiens|Callgraph generator for called or calling funcs|2022-04-20|ui|python3|MIT |
| [Calltree](https://github.com/elbiazo/calltree)|Eric Biazo|Generates calltree. Alternative view for callgraph|2026-11-18|binaryview, helper, ui|python3|MIT |
| [capa explorer](https://github.com/xusheng6/capa-explorer-binja)|xusheng6|capa explorer is a Binary Ninja UI plugin that integrates the FLARE team's open-source capa framework with Binary Ninja|2026-07-22|analysis, helper|python3|Apache 2.0 |
| [Char Arrays](https://github.com/elbee-cyber/analyze_char_arrays)|elbee|Displays char arrays by analyzing their use in functions|2023-01-18|binaryview, helper|python3|MIT |
| [CheckSecBN](https://github.com/NicoleFaye/CheckSecBN)|NicoleFaye|A static, Narly/checksec-style exploit-mitigation reporter for Binary Ninja.|2026-08-25|helper|python3|MIT |
| [Class Informer](https://github.com/NightfallCT/Class-Informer-Binary-Ninja)|NightfallCT|Reconstructs C++ class hierarchies from MSVC RTTI|2026-04-30|analysis|python3|MIT |
| [ClassyPP](https://github.com/CySHell/ClassyPP)|CyShell|Parse and extract class information from MSVC x86 32\64 bit C++ binaries.|2023-06-06|binaryview|python3|MIT |
| [Clean Tricks](https://github.com/janbbeck/CleanTricks)|Jan Beck|This plugin removes some simple known obfuscation techniques to cut down on the tedium.|2020-06-08|architecture, binaryview, core, helper, ui|python3|MIT |
| [Code Mode MCP Server](https://github.com/akrutsinger/binja-codemode-mcp)|Austyn Krutsinger|MCP server for LLM-assisted reverse engineering via code execution|2026-09-21|helper|python3|MIT |
| [COM GUID Resolver](https://github.com/y637F9QQ2x/com-guid-resolver)|Kazuma Matsumoto|Name COM GUIDs and type COM interface pointers|2026-12-15|helper|python3|MIT |
| [Comments Viewer](https://github.com/matteyeux/comments-viewer)|matteyeux|Binary Ninja comments viewer|2022-05-27|ui|python3|MIT |
| [CommentsAndSymbols](https://github.com/moval0x1/CommentsAndSymbols)|moval0x1|Show comments and symbols renamed during the analysis process.|2024-02-20|binaryview, ui|python3|MIT |
| [Container Formats Pack](https://github.com/y637F9QQ2x/container-pack)|Kazuma Matsumoto|Identifies and extracts entries from archive, firmware and installer containers|2026-12-14|helper|python3|MIT |
| [CoolSigMaker](https://github.com/unknowntrojan/binja_coolsigmaker)|unknowntrojan|SigMaker style plugin|2025-03-01|helper|rust|AGPLv3 |
| [CoolTypeOxidizer](https://github.com/unknowntrojan/binja_cooltypeoxidizer)|unknowntrojan|Provides a render layer that visually replaces C-style numeric types in HLIL with their Rust equivalents at zero runtime cost. (int64_t => i64)|2025-08-29|binaryview, helper, ui|python3|AGPLv3 |
| [Copy as Deeplink](https://github.com/pathtofile/binja_plugin_copy_deeplink)|pathtofile|Creates a deeplink to the current address and adds it to the clipboard|2025-05-18|helper|python3|MIT |
| [Copy As YARA](https://github.com/ald3ns/copy-as-yara)|alden (@birchb0y)|Let's you copy sections of disassembly formatted for YARA.|2025-04-14|helper|python3|MIT |
| [Coverage Explorer](https://github.com/y637F9QQ2x/coverage-explorer)|Kazuma Matsumoto|Code coverage overlay with set algebra|2026-12-15|helper|python3|MIT |
| [cryptoscan](https://github.com/Rami114/cryptoscan)|Ben Pottier|A plugin to detect several common crypto constructs and magic vars.|2023-09-22|binaryview, ui|python2, python3|MIT |
| [ctypes Export](https://github.com/jordan9001/ctypes_export)|Jordan Whitehead|Export types definitions as ctypes structures|2024-06-24|helper|python3|MIT |
| [Custom Context](https://github.com/psifertex/custom_context/)|Jordan Wiens|Add custom actions to the context menu|2026-05-26|ui|python3|MIT |
| [Dataflow Labels](https://github.com/y637F9QQ2x/dataflow-labels)|Kazuma Matsumoto|User-defined taint propagation over SSA|2026-12-14|helper|python3|MIT |
| [DBG Loader](https://github.com/gamozolabs/coff_nm)|Gamozo Labs, LLC|Load old COFF .dbg files as well as CAB-ed .db_ files!|2021-11-15|helper|python3|MIT |
| [decomp2dbg](https://github.com/mahaloz/decomp2dbg)|Zion Basque (@mahaloz)|Adds support for Binary Ninja decompilation in your debugger, curently only supports GDB|2026-07-14|core|python3|BSD 2-clause |
| [Deep Search](https://github.com/y637F9QQ2x/deep-search)|Kazuma Matsumoto|Hex, YARA, regex, text, integer and IL/Pseudo C search with clickable reports|2026-12-14|helper|python3|MIT |
| [DeGObfuscate](https://github.com/kryptoslogic/binja_degobfuscate)|Jamie Hankins|De-obfuscates strings inside of obfuscated Go binaries|2020-12-02|helper|python3|MIT |
| [Delphi Mapper](https://github.com/CTM1/BinjaDelphiMapper)|Claudio Teixeira|A plugin that renames Delphi functions according to a .map file produced by IDR.|2024-01-11|binaryview|python2, python3|MIT |
| [Delphi VMT Analyzer](https://github.com/ImNotAVirus/delphi_ninja)|ImNotAVirus|Find Delphi VMTs and generate their structures|2022-02-21|helper|python3|MIT |
| [Delphinja](https://github.com/psifertex/delphinja)|Jordan Wiens|Recovers Delphi/VCL class metadata, demangles Borland symbols, and ships WARP signatures for the Delphi runtime|2026-09-14|platform|python3|MIT |
| [Dependency analyzer](https://github.com/shizmob/binja-depanalyzer)|Shiz|Analyze dependencies and resolve obfuscated imports|2020-05-25|helper|python2, python3|MIT |
| [Dev Tools for Tantō](https://github.com/ElykDeer/tanto-devtools)|Elykdeer|Instruction Slices, IL Hierarchy Slices, Dominance Slices, and other tools for devs. Requires Tantō.|2026-04-15|helper, ui|python3|MIT |
| [devi](https://github.com/murx-/devi_binja)|@_murks|devi - DEvirtualize VIrtual calls in C++ binaries|2020-11-04|helper, ui|python3|MIT |
| [dewolf Decompiler](https://github.com/fkie-cad/dewolf)|fkie-cad|Research Decompiler to generate a C-like function representation|2026-07-11|helper, ui|python3|LGPL-2.1 |
| [Discord Integration](https://github.com/psifertex/discordpresence)|psifertex|Enables Discord Rich Presence Integration for Binary Ninja|2025-05-23|helper|python3|MIT |
| [Driver Triage](https://github.com/y637F9QQ2x/driver-triage)|Kazuma Matsumoto|Recovers WDM/KMDF dispatch routines and IOCTL codes and flags IOCTL risks|2026-12-14|helper|python3|MIT |
| [droog](https://github.com/amtal/droog)|amtal|PDF Reference Opcodes Or reGisters. Like IDA's FRIEND/AMIE or Ghidra's "Processor Manual..." right-click menu.|2024-06-24|helper|python3|AGPL-3.0 |
| [DUMB](https://github.com/toolCHAINZ/DUMB)|toolCHAINZ|DUMB: An Example Architecture for Binary Ninja|2020-03-01|architecture, binaryview|python3|MIT |
| [EFI Inspector](https://github.com/zznop/efi-inspector)|Brandon Miller|Binary Ninja plugin for inspecting UEFI firmware images|2024-02-28|helper|python3|MIT |
| [Emotet API+string deobfuscator](https://github.com/mauronz/binja-emotet)|Francesco Muroni|Deobufscate API calls and strings in unpacked Emotet samples.|2020-09-21|helper|python3|MIT |
| [ESP32 Loader](https://github.com/psifertex/bnesp32)|psifertex|Binary Ninja ESP32 View Loader|2026-02-21|binaryview|python3|MIT |
| [Espressif](https://github.com/jrozner/binja-espressif)|jrozner|Espressif chip support: Xtensa architectures for the ESP8266, ESP32, ESP32-S2 and ESP32-S3, and loading of firmware images, flash dumps, ELF files, mask ROM symbols/types and SVD peripheral registers for those and the RISC-V ESP32-C2, C3, C5, C6 and H2.|2026-10-12|architecture, platform|python3|MIT |
| [ethersplay Ethereum Architecture Plugin](https://github.com/crytic/ethersplay)|Trail of Bits|A disassembler and lifter for the Ethereum architecture.|2022-11-03|architecture|python3|AGPL-3.0-only |
| [Exception Flow](https://github.com/y637F9QQ2x/exception-flow)|Kazuma Matsumoto|Recover SEH, MSVC C++ EH and DWARF/LSDA exception handlers (x86, x64, ARM)|2026-12-14|helper|python3|MIT |
| [Explain Instruction](https://github.com/ehennenfent/binja_explain_instruction)|Eric Hennenfent|Displays a window that explains in simple English what an assembly instruction does|2021-10-10|helper, ui|python3|Apache 2 |
| [FindCodeCavesBN](https://github.com/NicoleFaye/FindCodeCavesBN)|NicoleFaye|A Binary Ninja plugin that scans all executable segments of a loaded binary for "code caves" — contiguous runs of filler bytes (0x90 NOP, 0xCC INT3, or 0x00 NULL) large enough to be useful for static patching or shellcode injection.|2026-07-20|helper|python3|MIT |
| [Fix stomped imports](https://github.com/nettitude/binja-fix-stomped-imports)|LRQA Nettitude|Recover the imports from a stomped PE header by pasting in an IAT dump from dynamic analysis.|2024-09-19|architecture, binaryview, core, helper, ui|python3|MIT |
| [FLIRT Loader](https://github.com/y637F9QQ2x/flirt-loader)|Kazuma Matsumoto|Apply IDA FLIRT signatures in Binary Ninja|2026-12-14|helper|python3|MIT |
| [Format String Analysis](https://github.com/nshp/binaryninja-printf)|Nick Shipp|Script to automatically annotate variadic printf functions|2023-03-08|helper|python3|MIT |
| [Format String Finder](https://github.com/Vasco-jofra/format-string-finder-binja)|jofra|Finds format string vulnerabilities|2019-07-15|helper|python3|MIT |
| [Frida](https://github.com/chame1eon/binaryninja-frida)|Chame1eon|A plugin to integrate the Frida dynamic instrumentation toolkit into Binary Ninja.|2020-06-01|helper|python3|MIT |
| [FridaForge](https://github.com/noobexon1/FridaForge)|noobexon1|Generate Frida scripts directly from Binary Ninja|2026-10-22|helper|python3|MIT |
| [Frinja](https://github.com/dzervas/frinja)|Dimitris Zervas|Frida plugin for Binary Ninja - continuation of BinRida by @c3r34lk1ll3r|2024-04-10|helper|python3|MIT |
| [FTAB Container Transform](https://github.com/lukbukkit/ftab-transform)|Lukas Arnold|Provides container transforms for firmware in Apple's FTAB format.|2026-09-11|binaryview|python3|MIT |
| [Function ABI](https://github.com/whitequark/binja_function_abi)|whitequark|A plugin that adds a GUI for changing function ABI.|2019-11-22|ui|python2, python3|BSD-0-clause |
| [Fuzzable](https://github.com/ex0dus-0x/fuzzable)|ex0dus-0x|Framework for Automating Fuzzable Target Discovery with Static Analysis|2023-11-22|ui|python3|MIT |
| [Game Boy Loader and Architecture Plugin](https://github.com/icecr4ck/bnGB)|Hugo Porcher (@icecr4ck)|A loader and diassembler for Game Boy ROMs.|2020-11-17|architecture, binaryview|python3|MIT |
| [Game ROM Loader](https://github.com/redthing1/binja_gameroms_plugin)|redthing1|Game ROM Loader for Binary Ninja|2026-03-16|architecture, binaryview, core, ui|python3|MIT |
| [GameCube DOL](https://github.com/PistonMiner/binaryninja-gc-dol)|Linus S. (aka PistonMiner)|GameCube DOL file BinaryView|2021-07-08|binaryview|python3|MIT |
| [GameCube symbol map loader](https://github.com/PistonMiner/binaryninja-gc-load-map)|Linus S. (aka PistonMiner)|GameCube symbol map loader|2021-07-08|helper|python3|MIT |
| [GEF-Binja](https://github.com/hugsy/gef-binja)|hugsy|Interface Binary Ninja with GDB-GEF easily.|2020-05-18|helper, ui|python3|MIT |
| [genesis](https://github.com/zznop/bn-genesis)|zznop|SEGA Megadrive/Genesis ROM Hacking Toolkit|2024-11-04|helper, ui|python3|MIT |
| [Ghinja](https://github.com/Martyx00/ghinja)|Martin Petran|Plugin to embed Ghidra Decompiler into Binary Ninja|2022-06-08|ui|python3|Apache-2.0 |
| [Go Calling Convention](https://github.com/PistonMiner/binaryninja-go-callconv)|Linus S. (aka PistonMiner)|Adds the "gocall" calling convention|2023-12-14|helper|python3|MIT |
| [GO Loader Assist](https://github.com/f0rki/bn-goloader)|Michael Rodler|Short script that parses go symbol table and renames/creates functions.|2021-02-02|ui|python2, python3|MIT |
| [Go Metadata Recovery](https://github.com/y637F9QQ2x/go-recover)|Kazuma Matsumoto|Recover Go function names, types and build info|2026-12-14|helper|python3|MIT |
| [GoLang binary parser](https://github.com/dipusone/golang_pclntab_parser)|Jacopo Ferrigno|BinaryNinja plugin to parse GoLang binaries and restore some information, like function names and type information|2025-07-29|ui|python3|MIT |
| [Golang Symbol Restore](https://github.com/d-we/binja-golang-symbol-restore)|Daniel Weber|Binary Ninja plugin for restoring function names from stripped Golang binaries|2020-10-19|helper|python3|MIT |
| [Golang Symbol Restore 1.18+](https://github.com/scmerrill/golang_1_18_restore_names)|Spencer Merrill|Binary Ninja plugin for restoring function names from stripped Golang binaries|2022-09-08|helper|python3|MIT |
| [GTIRB](https://github.com/adrianherrera/binaryninja-gtirb)|Adrian Herrera|Support the GrammaTech Intermediate Representation for Binaries (GTIRB) in Binary Ninja|2024-10-07|helper|python3|MIT |
| [HashDB](https://github.com/cxiao/hashdb_bn)|Cindy Xiao|Plugin for interacting with the OALabs HashDB service.|2024-10-02|helper, ui|python3|3-Clause BSD |
| [HashForge](https://github.com/y637F9QQ2x/hashforge)|Kazuma Matsumoto|Offline API-hash resolver with inline constant rendering|2026-12-14|helper|python3|MIT |
| [header-query](https://github.com/interruptlabs/header_query_bn)|Ashleigh Johannes|Import C header file types and function parameters from unprocessed or partial header files|2025-04-17|helper|python3|MIT |
| [Heap Lens](https://github.com/y637F9QQ2x/heap-lens)|Kazuma Matsumoto|glibc heap analyzer: chunks, arenas, tcache, free lists and corruption checks|2026-12-14|helper|python3|MIT |
| [Hex Integers in Python Console](https://github.com/CouleeApps/hex_integers)|Glenn Smith|Makes your integers print as hex in the python console.|2023-11-01|helper|python3|MIT |
| [hexfiles](https://github.com/toolCHAINZ/hexfiles)|toolCHAINZ|A simple loader for Motorola SREC, Intel HEX, and TI-TXT files.|2024-04-09|binaryview|python3|MIT |
| [HLIL Dump](https://github.com/atxsinn3r/BinjaHLILDump)|atxsinn3r|Dumps HLIL code to a directory|2020-06-07|helper|python2, python3|BSD-3-Clause |
| [Hyara](https://github.com/hyuunnn/Hyara)|Hyun Yi|YARA rule making tool for Binary Ninja, Cutter, and IDA|2023-11-13|ui|python2, python3|MIT |
| [Ibis](https://github.com/jonpalmisc/ibis)|jonpalmisc|Segment-accurate iBoot/SecureROM loader|2026-11-21|binaryview|python3|BSD 3-Clause |
| [iBoot64 Loader](https://github.com/BlackwingHQ/iBoot64Binja)|Blackwing Intelligence|Binary View for loading iBoot, SecureROM, etc. firmware|2020-10-01|binaryview|python3|MIT |
| [iBootLoader](https://github.com/EliseZeroTwo/iBoot-Binja-Loader)|EliseZeroTwo|iBoot/SecureROM Loader|2023-02-24|binaryview, helper|python3|ISC |
| [IDC Importer](https://github.com/Cryptogenic/idc_importer)|SpecterDev|Allows users to import idc database dumps from IDA into Binary Ninja.|2022-10-13|helper|python3|MIT |
| [IFL](https://github.com/leandrofroes/bn_ifl)|Leandro Froes|A small plugin that provides an user-friendly way to navigate between functions and their references.|2024-07-09|helper, ui|python3|CC BY 3.0 |
| [IL Rewrite Rules](https://github.com/y637F9QQ2x/il-rewrite-rules)|Kazuma Matsumoto|User-defined MLIL simplification rules|2026-12-14|core, helper|python3|MIT |
| [ilhierarchy](https://github.com/fabianfreyer/binja-il-hierarchy)|Fabian Freyer|Show current IL instruction hierarchy in sidebar|2022-02-06|core, ui|python3|MIT |
| [Improved Gameboy Architecture](https://github.com/samrussell/binja-gameboy)|Sam Russell (@samrussell)|A loader and diassembler for Game Boy ROMs.|2024-03-28|architecture, binaryview|python3|MIT |
| [Instruction Slicer](https://github.com/c3r34lk1ll3r/Instruction_Slicer)|Andrea Ferraris|Forward and backward instruction slicer|2020-11-25|helper|python2, python3|MIT |
| [Intel 8086 Architecture](https://github.com/whitequark/binja-i8086)|whitequark|A plugin providing the 16-bit Intel architecture.|2019-09-04|arch|python2, python3|BSD-0-clause |
| [IOC Harvester](https://github.com/y637F9QQ2x/ioc-harvester)|Kazuma Matsumoto|Extract and validate IOCs from binary strings|2026-12-14|helper|python3|MIT |
| [IoC Ninja](https://github.com/CX330Blake/ioc_ninja)|CX330|IoC Ninja is a Binary Ninja plugin that can improve the QoL of malware analysts.|2025-11-18|binaryview, core, helper, ui|python3|MIT |
| [JMPscare](https://github.com/fgsect/JMPscare-binja)|Lukas Seidel|Fuzzing Introspection for use with the JMPscare Toolkit.|2022-12-07|binaryview, core, helper, ui|python3|MIT |
| [JNIAnalyzer](https://github.com/Ayrx/binja-JNIAnalyzer)|Terry Chia (Ayrx)|Analysis scripts for Binary Ninja to work with Android NDK libraries.|2022-03-27|helper|python3|MIT |
| [JNIAtlas](https://github.com/nyxFault/JNIAtlas/)|nyxFault|Map JNI entry points from an APK and explore JNI→native call graphs.|2026-04-21|helper|python3|MIT |
| [Jump table branch editor](https://github.com/Vasco-jofra/jump-table-branch-editor)|jofra|A plugin that eases fixing jump table branches|2019-07-06|core, ui|python2, python3|MIT |
| [kallsyms](https://github.com/zznop/bn-kallsyms)|Brandon Miller|Parses output from /proc/kallsyms and applies symbols to the corresponding kernel BN database|2022-01-30|helper|python3|MIT |
| [keypatch](https://github.com/lwerdna/keypatch_binja)|lwerdna|Remake of keypatch plugin for Binary Ninja|2024-01-25|helper, ui|python3|Unlicense |
| [Leak Audit](https://github.com/Vector35/Leak-Audit)|Vector 35 Inc|A debugging tool for Binary Ninja plugin developers to detect and diagnose memory leaks related to BinaryView objects.|2025-11-11|helper|python3|Apache-2.0 |
| [Legacy Demangler](https://github.com/y637F9QQ2x/legacy-demangler)|Kazuma Matsumoto|Demangles Borland, Delphi and CodeWarrior names|2026-12-15|helper|python3|MIT |
| [Library Fingerprint](https://github.com/y637F9QQ2x/lib-fingerprint)|Kazuma Matsumoto|Detect statically linked libraries and their versions, with SBOM export|2026-12-14|helper|python3|MIT |
| [Lighthouse](https://github.com/gaasedelen/lighthouse)|Markus Gaasedelen|A Coverage Explorer for Reverse Engineers|2024-02-05|helper|python3|MIT |
| [Log Timeline](https://github.com/y637F9QQ2x/log-timeline)|Kazuma Matsumoto|Timestamped filterable log console|2026-12-15|helper|python3|MIT |
| [logrn](https://github.com/sum-catnip/logrn)|catnip|binary ninja plugin for abusing logging functions|2021-03-09|helper|python3|MIT |
| [LoongArch64](https://github.com/noah0x1/LoongArch64-Binary-Ninja-Binja-Plug-in)|Noah1|LoongArch64 Binary Ninja|2026-09-28|architecture|python3|MIT |
| [Magic Strings Namer](https://github.com/y637F9QQ2x/magic-strings)|Kazuma Matsumoto|Name functions from debug and log strings|2026-12-15|helper|python3|MIT |
| [Main Finder](https://github.com/y637F9QQ2x/entry-finder)|Kazuma Matsumoto|Find main, WinMain, DllMain and DriverEntry|2026-12-14|helper|python3|MIT |
| [MCP Server](https://github.com/MCPPhalanx/binaryninja-mcp)|Known Rabbit|MCP Server for Binary Ninja.|2025-05-11|helper, ui|python3|Apache-2.0 |
| [MCRIT](https://github.com/familiary/mcrit-plugin)|danielplohmann|Connects Binary Ninja to an MCRIT server. MCRIT (MinHash-based Code Relationship & Investigation Toolkit) is a framework for code similarity analysis.|2026-10-15|helper, ui|python3|GPLv3 |
| [MCRIT Similarity](https://github.com/r0ny123/mcrit-binja-similarity/)|Rony|Adds MCRIT as a similarity back-end|2026-10-31|helper|python3|GPL v3 |
| [Minidump Loader](https://github.com/redthing1/binja_minidump)|redthing1|Minidump Loader for Binary Ninja|2025-05-09|binaryview, core, ui|python3|MIT |
| [Mixed Boolean-Arithmetic (MBA) Deobfuscator](https://github.com/bliutech/mbased)|Benson Liu|Automatically simplify mixed boolean-arithmetic (MBA) obfuscation expressions.|2026-09-13|helper|python3|MIT |
| [MobiCore Loader Format](https://github.com/v-rzh/mclf-binja-loader)|vrzh|Loader for MobiCore trustlets and secure drivers.|2024-07-19|binaryview, helper|python3|MIT |
| [Mole](https://github.com/cyber-defence-campus/mole)|Damian Pfammatter and Sergio Paganoni|Uncover interesting paths using static backward slicing|2026-12-17|helper, ui|python3|Apache-2.0 |
| [Moon Analyzer](https://github.com/redthing1/binja_moonanalyzer)|redthing1|Analyze things on the Moon|2026-01-29|binaryview, core, ui|python3|MIT |
| [Motorola 68k Architecture Plugin](https://github.com/galenbwill/binaryninja-m68k)|Galen Williamson|A disassembler and lifter for the Motorola 68k architecture.|2022-06-10|architecture|python3|MIT |
| [msp430 Architecture](https://github.com/joshwatson/binaryninja-msp430)|Josh Watson|MSP430 Architecture Plugin for Binary Ninja|2022-02-02|architecture|python3|MIT |
| [MSP430X Lens](https://github.com/jdefrancesco/MSP430X-Lens)|Joey DeFrancesco|MSPX430-Lens adds MSP430X firmware support to Binary Ninja, with a focus on the MSP430F5438/MSP430F5438A memory map|2026-10-27|architecture|python3|MIT |
| [MSVC](https://github.com/0x1F9F1/binja-msvc)|Brick|Parses MSVC structures to improve analysis|2019-07-12|helper|python2, python3|MIT |
| [mtkview](https://github.com/osecurio/mtkview)|osecurio|Loads GFH preloader binaries and MTK Little Kernel partitions|2026-07-15|binaryview|rust|MIT License |
| [Nampa](https://github.com/thebabush/nampa)|Paolo Montesel (https://github.com/thebabush)|FLIRT for (binary) ninjas|2020-05-27|binaryview, core|python3|LGPL v3 |
| [Native Predicate Solver](https://github.com/ScriptWare-Software/native-predicate-solver_loader)|ScriptWare Software|Remove opaque predicates from binaries|2026-09-15|helper|python3|MIT |
| [Native SigScan](https://github.com/rikodot/binja_native_sigscan_loader)|rikodot|Find and create signatures|2024-08-13|helper|python2, python3|MIT |
| [NativeAOT](https://github.com/YungBinary/binja-nativeaot)|YungBinary|Recover .NET Native AOT metadata in Binary Ninja — type hierarchy, virtual methods, and string literals from symbol-stripped binaries.|2026-08-04|analysis, binaryview, platform|python3|MIT |
| [NEC850 Architecture](https://github.com/Accenture/NEC850_Architecture)|Accenture (Martin Petran)|Architecture plugin for Renesas RH850/V850 family of processors.|2025-01-22|architecture|C++|Apache-2.0 |
| [Notepad](https://github.com/jonpalmisc/bn-notepad)|Jon Palmisciano|A notepad for taking notes inside Binary Ninja.|2021-04-19||python3|MIT |
| [Notes](https://github.com/0cyn/notes)|0cyn|Obsidian-inspired Markdown Notes saved on BinaryView, w/ HLIL embedding/linking, multi-note support, and a lot of modern UI polish|2026-11-09|helper, ui|python3|MIT |
| [NT Native Types](https://github.com/y637F9QQ2x/nt-types)|Kazuma Matsumoto|Windows PEB/TEB/PE header types, ntdll prototypes and FS/GS access annotation|2026-12-15|helper|python3|MIT |
| [Obfuscation Analysis](https://github.com/mrphrazer/obfuscation_analysis)|Tim Blazytko, Nicolò Altamura|Analyze and simplify obfuscated code|2026-05-20|helper|python3|GPL-2.0 |
| [Obfuscation Detection](https://github.com/mrphrazer/obfuscation_detection)|Tim Blazytko|Automatically detect obfuscated code and other interesting code constructs|2026-05-20|helper|python3|GPL-2.0 |
| [Opaque Predicates Detective](https://github.com/yellowbyte/opaque-predicates-detective)|Yu-Jye Tung|detect opaque predicates|2021-04-10|helper|python2, python3|MIT |
| [OpenAI GPT3](https://github.com/WhatTheFuzz/binaryninja-openai)|Sean Deaton (@WhatTheFuzz)|Queries OpenAI's GPT3 to determine what a given function does.|2024-04-17|helper|python3|MIT |
| [Ordinal Resolver](https://github.com/y637F9QQ2x/ordinal-resolver)|Kazuma Matsumoto|Resolve PE ordinal imports to names and types|2026-12-15|helper|python3|MIT |
| [Original Xbox Executable Loader](https://github.com/xclusivor/binaryninja-xbe)|xclusivor|Loader for Original Xbox Executables|2023-11-13|binaryview|python3|MIT |
| [OSA Script (AppleScript bytecode)](https://github.com/psifertex/bnosa)|psifertex|Loader, disassembler and LLIL lifter for compiled AppleScript (.scpt, FasdUAS) bytecode, including run-only scripts.|2026-12-19|architecture, binaryview|python3|MIT |
| [Patch Ledger](https://github.com/y637F9QQ2x/patch-ledger)|Kazuma Matsumoto|Track, group, toggle and export byte patches|2026-12-15|helper, ui|python3|MIT |
| [pd-ninja](https://github.com/lockbox/pd-ninja)|lockbox|Playdate Console RE utilities|2023-03-01|helper|python3|MIT |
| [PE Anomaly Triage](https://github.com/y637F9QQ2x/pe-triage)|Kazuma Matsumoto|PE anomaly scoring and toolchain detection|2026-12-15|helper|python3|MIT |
| [PE Rebuilder](https://github.com/y637F9QQ2x/pe-rebuilder)|Kazuma Matsumoto|Rebuild a PE file from a memory dump using its IAT|2026-12-15|helper|python3|MIT |
| [permap](https://github.com/redballoonsecurity/permap)|jepson2k, dannyp303|Supports loading .per files into Binary Ninja.|2024-12-18|helper|python3|Apache-2.0 |
| [peutils](https://github.com/404d/peutils)|404'd|Binary Ninja plugin providing various niche utilities for working with PE binaries|2020-12-12|helper|python3|MIT |
| [PIC16](https://github.com/RevPanda/binaryninja-pic16)|RevPanda|PIC16 architecture plugin for Binary Ninja|2026-09-04|architecture|python3|MIT |
| [PowerPC VLE Extension](https://github.com/Martyx00/PowerPC-VLE-Extension)|Martin Petran|PowerPC VLE support via architecture extension.|2025-03-03|architecture|cpp|Apache-2.0 |
| [Pseudo C Dump](https://github.com/AsherDLL/PCDump-bn)|Asher Davila L.|Binary Ninja plugin to dump the Pseudo C generated by Binja into a folder.|2023-01-28|helper|python3|Apache-2.0 |
| [PSVitaLoader](https://github.com/computerman00/BinaryNinja-PSVitaLoader)|computerman00|PS Vita ELF/PRX2 loader plugin|2024-09-19|helper|python3|MIT |
| [ptxNinja](https://github.com/seekbytes/ptxNinja)|seekbytes|CUDA based ptx architecture support|2026-03-06|architecture|python3|GPL v3 |
| [Python bytecode](https://github.com/Njord0/BNPyc)|Njörd|Python bytecode (.pyc) support for Binary Ninja|2024-03-03|architecture, binaryview|python3|MIT |
| [QSettings Viewer](https://github.com/psifertex/qsview)|Jordan Wiens|QSettings Viewer|2026-08-11|helper, ui|python3|MIT |
| [Quick Actions](https://github.com/y637F9QQ2x/quick-actions)|Kazuma Matsumoto|Cycle constant displays, edit constants, step through variable uses|2026-12-15|helper|python3|MIT |
| [Quick Rename](https://github.com/y637F9QQ2x/quick-rename)|Kazuma Matsumoto|Deterministic rule-based variable naming|2026-12-15|helper|python3|MIT |
| [recursion](https://github.com/zznop/bn-recursion)|zznop|Locate and annotate direct and indirect recursion|2020-07-22|helper|python3|MIT |
| [Renesas M16C Architecture](https://github.com/whitequark/binja-m16c)|whitequark|A plugin providing the Renesas M16C architecture.|2020-01-19|architecture|python3|BSD-0-clause |
| [Renesas V850 architecture plugin](https://github.com/tizmd/binja-v850)|Tomonori Izumida <tizmd@iij.ad.jp>|An architecture plugin for Renesas V850 series|2022-11-07|architecture|python3|MIT |
| [ret-sync](https://github.com/bootleg/ret-sync)|Alexandre Gazet|Helper plugin to synchronize Binary Ninja with a debugging session|2022-01-21|helper|python3|MIT |
| [ReverserAI](https://github.com/mrphrazer/reverser_ai)|Tim Blazytko|Provides automated reverse engineering assistance through the use of local large language models (LLMs) on consumer hardware.|2026-05-20|helper|python3|GPL-2.0 |
| [revsync](https://github.com/lunixbochs/revsync)|lunixbochs|Realtime IDA Pro and Binary Ninja sync plugin|2020-05-14|ui|python2, python3|MIT |
| [Rikugan](https://github.com/buzzer-re/Rikugan/)|buzzer-re|Rikugan reverse engineering companion for Binary Ninja.",|2026-09-25|helper, ui|python3|MIT |
| [ripr](https://github.com/pbiernat/ripr)|Patrick Biernat|Package binary code as a Python class backed by Unicorn-Engine|2022-07-08|helper|python3|MIT |
| [ROPNinja](https://github.com/alessaba/ROPNinja)|alessaba|Modern Binary Ninja ROP gadget sidebar and split-pane explorer.|2026-06-19|helper, ui|python3|MIT |
| [RopView](https://github.com/elbee-cyber/RopView)|elbee|RopView is a gadget analysis framework for BinaryNinja capable of granular per-instruction based analysis and complex logical queries.|2025-02-25|binaryview, helper, ui|python3|MIT |
| [Rust Demangle](https://github.com/inspier/BinjaRustDemangler)|inspier|Demangles Rust symbols.|2023-07-09|helper|python3|MIT |
| [Rust Metadata Carver](https://github.com/decoderloop/rust_metadata_carver)|Decoder Loop Technologies|Binary Ninja plugin to find metadata from Rust binaries|2026-08-02|helper, platform|python3|MIT |
| [Rust String Slicer](https://github.com/cxiao/rust_string_slicer)|Cindy Xiao|Rust binary string recovery plugin|2026-01-11|helper|python3|MIT |
| [Rust Type Layout Helper](https://github.com/cxiao/rust_type_layout_helper_bn)|Cindy Xiao|An extremely experimental Binary Ninja importer for the type layout information emitted by the -Zprint-type-sizes flag of the Rust compiler.|2026-03-19|helper|python3|MIT |
| [Screenshot Ninja](https://github.com/jonpalmisc/screenshot_ninja)|jonpalmisc|Easily capture Binary Ninja screenshots in ultra-high resolution|2025-11-13|helper|python3|MIT |
| [scylla-ninja](https://github.com/ScriptWare-Software/scylla-ninja)|Script-Ware Software|Automated ScyllaHide injection and setup/configuration for Binary Ninja's debugger|2025-10-08|helper, ui|python3|MIT |
| [SEH Helper](https://github.com/EliseZeroTwo/SEH-Helper)|EliseZeroTwo|Helper for exploring structured exception handlers in PEs|2022-02-19|helper, ui|python3|MIT |
| [semgrep-bn](https://github.com/interruptlabs/semgrep_bn)|Samman Palihapitiya|Search code with Semgrep|2025-02-04|helper|python3|MIT |
| [SENinja](https://github.com/borzacchiello/seninja)|Luca Borzacchiello|Symbolic execution plugin for BinaryNinja|2024-02-24|helper|python3|2-Clause BSD |
| [SEPROM Loader](https://github.com/matteyeux/seprom-loader)|matteyeux|Binary View for loading 32 bits and 64 bits Apple SEPROM|2023-07-17|binaryview|python3|MIT |
| [Shellcode-IDE](https://github.com/CX330Blake/Shellcode-IDE)|CX330Blake|Shellcode IDE makes developing and analyzing shellcode much more convenient.|2025-11-19|binaryview, helper, ui|python3|MIT |
| [Shellcoder](https://github.com/0xricksanchez/Shellcoder)|434b|Interactive shellcode disassembler/assembler|2026-07-28|helper|python3|Apache 2.0 |
| [Sig Scanner - Binary Ninja](https://github.com/S1ckZer/Sig-Scanner---Binary-Ninja)|S1ckZer|Sidebar widget for IDA-style byte pattern signature scanning and generation.|2026-03-27|ui|python3|MIT |
| [Simple YARA Generator](https://github.com/1337-42/SimpleYaraBN)|Remco Sprooten|Generate YARA rules from selected assembly instructions with intelligent architecture-aware wildcarding. Features real-time preview, per-instruction wildcard control, and Capstone Engine integration for accurate opcode preservation across x86/x64, ARM/A...|2025-07-01|ui|python3|MIT |
| [Sludge Content Sidebar](https://github.com/CouleeApps/sludge_content_sidebar)|Glenn Smith|Brainrot stimulator|2026-04-01|helper, ui|python3|MIT |
| [Sourcery Pane](https://github.com/mechanicalnull/sourcery_pane)|mechanicalnull|Synchronized source code pane for debug binaries|2019-07-15|helper, ui|python2, python3|MIT |
| [String Decoder](https://github.com/y637F9QQ2x/string-decoder)|Kazuma Matsumoto|Decrypt strings with built-in and custom ciphers|2026-12-15|helper|python3|MIT |
| [String Recognizers](https://github.com/y637F9QQ2x/string-recognizers)|Kazuma Matsumoto|Finds Delphi, BSTR, UNICODE_STRING, std::string and stack strings, also in HLIL|2026-12-15|helper|python3|MIT |
| [Struct Merge](https://github.com/y637F9QQ2x/struct-merge)|Kazuma Matsumoto|Merge duplicate structs with conflict resolution|2026-12-15|helper|python3|MIT |
| [Swatch](https://github.com/psifertex/Swatch)|psifertex (original by lele394)|Browse, preview, and install themes from within Binary Ninja. Shows live linear and graph view previews before switching.|2026-08-20|ui|python3|MIT |
| [Swift Analyzer](https://github.com/FFRI/binja-swift-analyzer)|Koh M. Nakagawa|Binary Ninja plugin for analyzing Swift binaries|2025-10-20|core, helper|python3|Apache License, Version 2.0 |
| [Swift Demangler](https://github.com/saagarjha/binja-swift-demangler)|Saagar Jha|Demangles Swift functions.|2025-06-01|architecture, binaryview, core, helper, ui|python3|MIT |
| [Switch Loader](https://github.com/EliseZeroTwo/Switch-Binja-Loader)|EliseZeroTwo|Loader for common Nintendo Switch binaries|2020-07-22|binaryview, helper|python3|ISC |
| [Symbol Exporter](https://github.com/y637F9QQ2x/symbol-exporter)|Kazuma Matsumoto|Export names and types as ELF/DWARF symbols|2026-12-15|helper|python3|MIT |
| [Symgrate2 Plugin](https://github.com/travisgoodspeed/symgrate2-binja-plugin)|Travis Goodspeed|This is a client plugin for recovering symbols using the Symgrate2 server.|2021-09-11|helper|python3|MIT |
| [Syscaller](https://github.com/carstein/Syscaller)|Michal Melewski|Decorate encountered syscalls with details like name and arguments|2019-07-15|helper|python3|MIT |
| [Tag Team](https://github.com/psifertex/tagteam)|psifertex|Tags functions using emoji for a number of interesting characteristics|2021-03-12|helper|python3|Apache-2.0 |
| [TE Loader](https://github.com/zznop/te-loader)|Brandon Miller|Binary Ninja plugin for loading EFI Terse Executable files|2024-02-28|architecture|python3|MIT |
| [themida-unmutate-bn](https://github.com/ergrelet/themida-unmutate-bn)|Erwan Grelet|Static deobfuscator for Themida, WinLicense and Code Virtualizer 3.x's mutation-based obfuscation.|2024-07-28|helper|python3|GPL-3.0-or-later |
| [Threatray](https://github.com/cod3nym/threatray-binja)|Jonathan Peters|This community plugin integrates Threatray functionalities directly into Binary Ninja.|2026-11-18|helper||MIT |
| [Translation Plugin](https://github.com/psifertex/translation-plugin)|psifertex|Translate strings and symbols|2025-09-26|helper|python3|MIT |
| [Type Oxidizer](https://github.com/austinzwile/TypeOxidizer)|austinzwile / azw|TypeOxidizer converts the C-Style types in your HLIL / decompilation to their Rust equivalents for easier reading / interpretation and shorter decompilation.|2025-02-24|binaryview, helper, ui|python3|MIT |
| [TypeLib Exporter](https://github.com/SmoothHacker/TypeLib-Exporter)|SmoothHacker|This plugin compiles exported functions and its corresponding types into a type library. Type libraries can also be applied to existing bndbs through this plugin.|2025-12-31|binaryview, helper, ui|python3|MIT |
| [UPX Unpacker](https://github.com/y637F9QQ2x/upx-unpacker)|Kazuma Matsumoto|Unpack UPX-packed PE and ELF binaries|2026-12-15|helper|python3|GPLv2 |
| [VirusTotal Code Insights](https://github.com/txhaflaire/virustotal_code_insights)|thijs.xhaflaire|Analyze a function or highlighted code using VirusTotal Code Insights (Google Threat Intelligence).|2025-12-09|architecture, binaryview, core, helper, ui|python3|MIT |
| [VMNDH-2k12 Architecture Plugin](https://github.com/verylazyguy/binaryninja-vmndh)|verylazyguy|A disassembler and lifter for the VMNDH-2k12 architecture.|2019-07-10|architecture|python2, python3|MIT |
| [vt-binary-ninja-plugin](https://github.com/kevinmuoz/vt-binary-ninja-plugin)|Kevin Muñoz|Integrates VirusTotal's powerful analysis capabilities directly into your reverse engineering workflow.|2026-09-13|core, helper, ui|python3|Apache-2.0 |
| [VTIL Plugin](https://github.com/vtil-project/VTIL-BinaryNinja)|dword64 and layle|Integrates the VTIL (Virtual-machine Translation Intermediate Language) Project with Binary Ninja|2026-11-17|architecture, binaryview|python2, python3|BSD-3-Clause |
| [VulnFanatic-NG](https://github.com/Martyx00/VulnFanatic-NG)|Martyx00|LLM-assisted vulnerability research over Binary Ninja decompiler output.|2026-06-19|helper, ui|python3|Apache 2.0 |
| [WASM Plugin](https://github.com/ivision-research/binjawa)|Meador Inge|This is a plugin for disassembling and lifting WASM images..|2020-06-30|architecture, binaryview|python3|MIT |
| [Windows Driver Analyzer](https://github.com/shareef12/driveranalyzer)|shareef12|Find IRP dispatch routines and valid IOCTLs in a Windows kernel driver|2019-08-08|helper|python2, python3|MIT |
| [Windows Ioctl Resolver](https://github.com/estr3llas/ioctl_resolver)|estr3llas|Resolves Windows IOCTLs from a local WDK|2026-03-04|helper, platform|python3|MIT |
| [Windows Syscall Resolver](https://github.com/y637F9QQ2x/syscall-resolver)|Kazuma Matsumoto|Resolve direct and indirect NT syscalls by build|2026-12-15|helper|python3|MIT |
| [Work List](https://github.com/y637F9QQ2x/work-list)|Kazuma Matsumoto|Structured analysis TODO tracker in BNDB|2026-12-15|helper, ui|python3|MIT |
| [x64dbgbinja](https://github.com/x64dbg/x64dbgbinja)|x64dbg|Official x64dbg plugin for Binary Ninja.|2026-01-03|sync|python3|MIT |
| [XNU Sysctl Hunter](https://github.com/xpcmdshell/SysctlHunter)|actae0n|XNU Sysctl Hunter is a tool for analyzing Kexts that will automatically identify, type, and tag sysctl OIDs, as well as correct the prototypes of their OID handler functions. It contains a Binary Ninja plugin action, as well as a headless script for cli...|2021-07-22|helper|python3|MIT |
| [XProtect Remediator Analyzer](https://github.com/FFRI/binja-xpr-analyzer)|Koh M. Nakagawa|XProtect Remediator Analyzer is a plugin analyzing XProtect Remediator binaries.|2025-10-20|core, helper|python3|Apache version 2.0 |
| [Xref Inspector](https://github.com/y637F9QQ2x/xref-inspector)|Kazuma Matsumoto|Cross-references classified by access type|2026-12-15|helper|python3|MIT |
| [Xtensa Architecture Support and ESP8266 Loader](https://github.com/nicabi/binja-xtensa2)|Nicolae Binica|Xtensa Architecture Support and ESP8266 Image Loader|2025-08-30|architecture, binaryview|python3|MIT |
| [YARA Scan](https://github.com/trib0r3/binja-yara)|trib0r3|YARA signatures|2020-05-26|binaryview, core|python3|MIT |
| [μBlaze Architecture Plugin](https://github.com/amtal/microblaze)|amtal|Configurable soft core for Xilinx FPGAs.|2022-05-29|architecture|python3|MIT |