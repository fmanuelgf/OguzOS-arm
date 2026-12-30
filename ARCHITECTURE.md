# OguzOS Architecture

This document explains how OguzOS is built, started, and operated at runtime. It is intended as a guide for reading, debugging, and extending the codebase.

## System Overview

OguzOS is a single-binary, bare-metal operating system for ARM64. It has no standard library, no libc, no process scheduler, and no protection domains. The linker places the kernel and all compiled subsystems at `0x40080000` in QEMU/UTM memory.

The repository is organized as one freestanding C++17 monolith:

```text
_start
  -> ARM64 bootstrap
  -> kernel_main()
       -> device initialization
       -> filesystem and configuration
       -> app registration
       -> GUI or UART shell
```

The major subsystems are:

| Area | Responsibility |
|---|---|
| `arch/` | ARM64 bootstrap, exception vectors, linker layout |
| `kernel/` | System initialization and selection of GUI or shell |
| `drivers/` | UART, virtio-blk, ramfb, mouse, keyboard, and virtio-net |
| `fs/` | Hierarchical in-memory filesystem and disk persistence |
| `net/` | Ethernet, ARP, IPv4, ICMP, UDP, DHCP, DNS, HTTP, NTP |
| `gui/` | Desktop, windows, taskbar, explorer, input, and rendering |
| `apps/` | Native GUI applications implementing the `OgzApp` interface |
| `shell/` | UART command loop and shared command implementations |
| `lib/` | Custom strings and memory helpers, settings, environment, menu, associations, and syslog |
| `lang/` | Mini C# parser/interpreter for console and GUI programs |
| `scripts/` | QEMU and image-generation helpers |
| `build/` | Generated `.o`, ELF, and raw binary files |

## Build and Link Pipeline

The `Makefile` explicitly lists every source file and object file. New `.cpp` files must be added to both the object list and the appropriate build rule; the build system does not discover sources automatically.

The cross-compiler must provide an AArch64 target. The Makefile tries `aarch64-elf-`, `aarch64-none-elf-`, and `aarch64-linux-gnu-` prefixes and supports an explicit override:

```bash
CROSS=aarch64-linux-gnu- make
```

The C++ compile flags disable exceptions and RTTI and use:

```text
-ffreestanding
-nostdlib
-nostartfiles
-fno-exceptions
-fno-rtti
-std=c++17
```

The build proceeds in two important stages:

1. Each assembly and C++ source is compiled into `build/*.o`.
2. The linker applies `arch/linker.ld`, producing `build/oguzos.elf`, followed by `objcopy`, producing the raw `build/oguzos.bin` loaded by QEMU or UTM.

The linker script:

- Loads `_start` at `0x40080000`.
- Places `.text.boot` first.
- Defines `__bss_start` and `__bss_end` for the bootstrap code to clear.
- Discards nonessential exception-frame and comment sections.

Relevant targets include `make`, `make run`, `make gui`, `make debug`, `make distclean`, and `make dump`.

`make run` adds virtio-blk and virtio-net to QEMU and starts in text mode. `make gui` additionally adds ramfb, virtio-tablet, and virtio-keyboard. `make distclean` deletes `disk.img`; this is necessary after filesystem layout or persisted-format changes because boot otherwise restores the stale disk image instead of initializing the default filesystem.

## Boot Sequence

### 1. ARM64 bootstrap

Execution starts in `arch/boot.S` at `_start`.

The primary CPU:

1. Reads `MPIDR_EL1` and parks every CPU except CPU 0.
2. Sets its stack pointer to `_start`, which is the top of the kernel image's 64 KB boot stack.
3. Clears the BSS section.
4. Writes `exception_vectors` into `VBAR_EL1`.
5. Calls `kernel_main()`.

CPU 0 does not return to the assembly entry path during normal operation. Secondary CPUs execute `wfe` forever.

If `kernel_main()` unexpectedly returns, the primary CPU parks itself in `wfe`.

### 2. Kernel initialization

`kernel/kernel.cpp::kernel_main()` is the root of system initialization. It calls subsystems in this order:

1. Initialize the PL011 UART for output.
2. Initialize virtio-blk.
3. Initialize ramfb.
4. Initialize the virtio tablet mouse.
5. Initialize the virtio keyboard.
6. Initialize virtio-net and the protocol stack.
7. Synchronize the clock over NTP when network setup succeeds.
8. Restore the filesystem from disk or create the default filesystem.
9. Load settings and apply resolution changes.
10. Initialize environment variables.
11. Initialize file associations.
12. Initialize file logging through syslog.
13. Register all native `.ogz` applications.
14. Create `/bin` descriptors and built-in C# applications.
15. Load or create the start-menu configuration.
16. Print the UART banner.
17. Start the GUI when ramfb is available, otherwise fall back to the UART shell.

This order matters: settings and file associations require the filesystem, while syslog enables file logging only after `fs::init()` or `fs::load_from_disk()` has run.

## Device and Hardware Layer

### UART

`drivers/uart.cpp` accesses the PL011 UART MMIO device used by QEMU's `virt` machine. The UART is used for:

- The text-mode shell
- Boot and diagnostic output
- ANSI terminal control
- Serial input while the GUI is running
- Capture of functions that normally print directly to UART

The GUI terminal starts and stops UART capture with `uart::capture_start()` and `uart::capture_stop()` so commands such as `ping` can render captured output inside a terminal window.

### Virtio block storage

`drivers/disk.cpp` scans the MMIO virtio devices and finds device ID 2. It initializes a legacy virtio or modern virtio queue and exposes sector reads and writes.

The filesystem uses disk sector 0 for an `OGUZFS01` header and subsequent sectors for a serialized copy of the in-RAM node array.

### Framebuffer and graphics

`drivers/fb.cpp` discovers ramfb and provides the framebuffer dimensions and memory address.

`gui/graphics.cpp` maintains a double buffer and exposes primitives such as rectangles, text, pixels, and lines. `gfx::swap()` copies the backbuffer to the physical framebuffer. The GUI calls `gfx::swap()` only after a redraw is requested.

### Mouse and keyboard

`drivers/mouse.cpp` implements the virtio-tablet. `drivers/keyboard.cpp` implements the virtio-keyboard. The GUI also checks UART input, allowing a serial arrow-key escape sequence or character input even in GUI mode.

The GUI loop is polled rather than interrupt-driven. The mouse and keyboard are checked every iteration, and the desktop calls `asm volatile("yield")` to avoid continuously spinning.

### Timer, shutdown, and reboot

ARM's generic timer is read with `cntpct_el0` and `cntfrq_el0`. It supplies uptime and double-click timing.

Shutdown and reboot use PSCI hypervisor calls. Before shutdown, the GUI explicitly calls `fs::sync_to_disk()`.

## Filesystem

`fs/` implements a fixed-size hierarchical filesystem entirely in RAM:

- 128 nodes
- 64 characters for each name
- 8 KB content per file
- 32 children per directory

`fs::Node` contains a name, file/directory type, content, parent, and child indices. The node pool is a global array in `fs.cpp`, and node 0 is always `/`.

The in-process working directory is an index into that pool. `fs::cd()` and `fs::resolve()` support absolute paths, relative paths, `.`, `..`, and `/`.

Default directories are:

```text
/bin
/home
/etc
/tmp
/var
```

The default `/home/Desktop` and welcome files are created during filesystem initialization.

### Disk persistence

`fs::sync_to_disk()` writes a header, node count, node size, working-directory index, and the node array to virtio-blk.

`fs::load_from_disk()` verifies the magic and node size, restores the node array and working directory, and reports success. Boot calls `load_from_disk()` before application registration. On failure, it calls `fs::init()` instead.

The configuration subsystems call `fs::sync_to_disk()` as part of save operations:

- `/etc/settings`
- `/etc/filetypes`
- `/etc/menu`

The C# source and application files are ordinary FS nodes. Persisting the filesystem therefore preserves user files, associations, menu entries, and settings.

## Configuration Subsystems

All persistent configuration is loaded after the filesystem is available.

### Settings

`lib/settings.cpp` stores timezone, desktop color, keyboard layout, and display resolution in `/etc/settings`.

`settings::load()` is called during boot. In graphical mode, the kernel applies the saved resolution if it differs from ramfb's default.

### File associations

`lib/assoc.cpp` maps filename extensions to registered app IDs in `/etc/filetypes`.

Boot sets defaults for text, source, solution, and C# file extensions if no saved associations exist.

When a file is opened, the GUI checks:

1. Is it a native `.ogz` app ID?
2. Does `/etc/filetypes` contain an association?
3. Otherwise, open the built-in text viewer.

### Environment variables

`lib/env.cpp` initializes in-memory environment variables. This data is not persisted to disk. Shell commands such as `export` and `unset` update it directly.

### Menu configuration

`lib/menu.cpp` stores start-menu entries in `/etc/menu`.

Entries have types for applications, shortcuts, commands, separators, File Explorer, About, Restart, and Shutdown. The GUI calls `build_menu()` once at GUI startup and converts the persisted entries into menu rendering state.

## Application Model

Native applications are compiled into the kernel and implement `struct OgzApp` from `apps/app.h`.

An app provides:

- Display name and ID
- Default window width and height
- `on_open`
- `on_draw`
- `on_key`
- `on_arrow`
- `on_close`
- Optional mouse, scroll, and file-opening callbacks

Each window contains an 8192-byte private `app_state` buffer. The window manager zeros this state before `on_open()` and passes it to all callbacks. Applications normally cast it to a private state structure.

The app registry in `apps/registry.cpp` stores up to 16 registered apps. Registration:

1. Stores the `OgzApp*`.
2. Creates a `/bin/<id>` node in the filesystem.
3. Writes a descriptor containing `#!/ogz`, name, ID, and type.

The menu is separate from the registry. Only registered apps added to `/etc/menu` appear in the start menu, while `/bin` remains the executable/app descriptor namespace.

### Built-in applications

| App | Source | Purpose |
|---|---|---|
| Notepad | `apps/notepad.ogz.cpp` | Text editing and file save/open |
| Terminal | `apps/terminal.ogz.cpp` | Windowed command shell |
| Task Manager | `apps/taskman.ogz.cpp` | System and window status |
| Settings | `apps/settings.ogz.cpp` | Region, display, keyboard, background, files, and menu |
| Browser | `apps/browser.ogz.cpp` | HTTP/proxy-based browsing |
| C# IDE | `apps/csharp.ogz.cpp` | C# editing and project/solution support |
| C# GUI Host | `apps/csgui.ogz.cpp` | Runs C# GUI source with callbacks and widgets |

## GUI Runtime

`gui::run()` in `gui/gui.cpp` is the graphical desktop event loop.

Startup behavior:

1. Initialize graphics.
2. Build the start menu from `/etc/menu`.
3. Open an explorer window for `/`.
4. Enter the event loop.

Each loop iteration:

1. Poll the virtio mouse.
2. Detect mouse-down, mouse-up, movement, dragging, resizing, scrolling, and double-clicking.
3. Poll UART input.
4. Poll the virtio keyboard.
5. Dispatch keys and arrows to dialogs, explorers, or the active app.
6. Check whether the GUI should exit.
7. Render and swap the framebuffer only if `needs_redraw` is true.

The GUI manages up to eight `Window` structures. Each window tracks position, size, title, visibility, minimization/maximization state, window type, and app-specific state.

The window types are:

- `WIN_EXPLORER`: filesystem browser
- `WIN_TEXTVIEW`: fallback read-only text viewer
- `WIN_APP`: callback-based native or C#-hosted application

### Opening files

`gui::open_file(path, content)` performs the file-opening flow:

```text
extract basename
  |
  +-- basename ends in .ogz and is registered -> open native app
  |
  +-- basename ends in .ogz and is not registered -> run via C# GUI host
  |
  +-- extension is associated -> call app on_open_file()
  |
  +-- no association -> open built-in text viewer
```

Opening an app creates a window and invokes `on_open()`. If a file was also selected, `on_open_file()` is called afterward.

### Input dispatch

Input coordinates are intentionally different for applications and the window manager:

- Window and titlebar coordinates are screen-relative.
- `on_click()`, `on_mouse_down()`, `on_mouse_move()` receive content-relative coordinates.
- `on_draw()` receives content origin and content width/height.

While an app callback is running, the GUI uses `try_enter()` / `try_leave()` to establish synchronous exception recovery.

## UART and GUI Shells

OguzOS has two command frontends:

| Frontend | Entry point | Output |
|---|---|---|
| UART shell | `shell/shell.cpp` | `uart::puts()` |
| GUI terminal | `apps/terminal.ogz.cpp` | terminal scrollback buffer |

The implementations in `shell/commands.cpp` are shared through `cmd::OutFn`, a callback that accepts both a context pointer and text:

```cpp
using OutFn = void (*)(void *ctx, const char *text);
```

The UART shell adapts its output to UART. The GUI terminal adapts it to `TermState::output`. This prevents core commands from having to know which UI is running.

The UART shell keeps command history and parses arguments. `shell::run()` prints a prompt, reads a line, dispatches the command, and repeats forever.

The GUI terminal maintains its own working-directory string and scrollback buffer. It dispatches commands separately but may call the same shared command implementations.

When adding a command:

1. Implement it in `shell/commands.cpp` and expose it in `shell/commands.h`.
2. Add dispatch to `shell/shell.cpp`.
3. Add dispatch to `apps/terminal.ogz.cpp`.
4. Update help text in both shells.
5. Capture UART output in the GUI terminal if the implementation prints directly to UART.

## Network Stack

The network implementation is split between two layers:

- `drivers/net.cpp` / `drivers/netdev.h`: virtio-net MMIO, RX/TX queues, and Ethernet frame delivery.
- `net/net.cpp` / `net/net.h`: protocol logic and network addresses.

Supported protocols include:

- Ethernet
- ARP
- IPv4
- ICMP
- UDP
- DHCP
- DNS
- HTTP
- NTP

At boot:

1. Virtio-net initializes device queues and receives the MAC address.
2. The protocol stack sends DHCP requests.
3. QEMU user networking generally assigns `10.0.2.15`.
4. The gateway is `10.0.2.2`.
5. The DNS server is `10.0.2.3`.
6. NTP attempts to synchronize the system clock.

The network code converts between ARM64 little-endian values and network byte order explicitly for protocol headers. It uses the ARM timer for delays and response waits.

## C# Interpreter

`lang/csharp.cpp` is a small interpreter, not a compiled .NET runtime.

It tokenizes source text, prescans classes and functions, scans variables, and executes a mini set of C#-like syntax.

### Console mode

`csharp::run(source, output, output_size)`:

1. Resets interpreter state.
2. Tokenizes the source.
3. Finds `Main()`.
4. Executes its block.
5. Writes `Console.WriteLine()` and `Console.Write()` output to a caller-supplied buffer.

The shell command `csrun` and the C# IDE use this mode.

### GUI mode

`csharp::init(source)`:

1. Parses the program.
2. Executes `Main()` to initialize variables and widgets.
3. Makes callback functions available to the host.

The C# GUI host then forwards callbacks:

| Host action | C# callback |
|---|---|
| Draw window content | `OnDraw(width, height)` |
| Mouse click | `OnClick(x, y)` |
| Keyboard input | `OnKey(key)` |
| Arrow input | `OnArrow(direction)` |

The interpreter provides drawing primitives and widgets including `Label`, `Button`, `TextBox`, `CheckBox`, and `Panel`. The host's `C# App` window owns no interpreter state beyond its own `CsGuiState`; parsing and interpreter globals live in `lang/csharp.cpp`.

Solution files use a simple text format:

```text
#OguzSln v1
Name=MyProject
Type=Console
File=Program.cs
File=Utils.cs
```

The C# IDE stores solution files and their source files in the OguzOS filesystem.

## Exception and Crash Recovery

`arch/exception.S` installs a vector table and provides a limited setjmp/longjmp-style recovery mechanism for app callbacks.

Before calling application code, the GUI calls `try_enter()`. This saves callee-saved registers and stack pointer, then activates `_try_active`.

If a synchronous exception occurs:

1. `sync_handler` sees that recovery is active.
2. It restores the saved registers and stack pointer.
3. It clears the active flag.
4. It returns to the `try_enter()` call site with status 1.

The GUI then closes or reports the failed app callback.

`try_leave()` disables recovery after a callback completes normally. This is a narrow recovery mechanism, not a process or memory-safety system:

- It does not isolate applications.
- It does not restore heap or filesystem state.
- It handles only the synchronous exception path configured in the table.
- Other exception types park on `wfe`.

## Memory and Runtime Model

OguzOS is single-threaded and has no virtual-memory mapping or user/kernel privilege split.

Important implications:

- All objects share the kernel address space.
- The kernel's C++ objects are statically allocated or allocated from global arrays.
- The filesystem, app registry, window list, network queues, and disk queues all use fixed limits.
- There is no heap or standard container library.
- String and memory operations use `lib/string.cpp`.
- Many subsystems use arrays and explicit index-based allocation instead of STL containers.
- Callback crash recovery is not equivalent to OS process isolation.

The app state limit is 8192 bytes per window, and the GUI allows at most eight simultaneous windows.

## Typical Execution Paths

### Shell command

```text
UART input
  -> shell::run()
  -> shell::execute()
  -> command implementation or cmd::OutFn
  -> fs/network/settings/app callback
  -> uart::puts()
```

### GUI terminal command

```text
Keyboard input
  -> terminal::on_key()
  -> term_exec()
  -> cmd::OutFn = term_out
  -> shared command implementation
  -> term_append()
  -> window redraw
```

### Native GUI app

```text
Start menu or explorer
  -> apps::find(app_id)
  -> gui::create_window()
  -> app->on_open(app_state)
  -> GUI input loop
  -> app->on_draw/on_key/on_click/...
  -> gfx::swap()
  -> app->on_close(app_state)
```

### C# GUI program

```text
.csg or .ogz file opened
  -> csgui.ogz host
  -> csgui_open_file()
  -> csharp::init(source)
  -> csharp::call_draw/call_click/call_key/call_arrow
  -> Gfx and Widget interpreter calls
  -> ramfb redraw
```

### File-system persistence

```text
Settings/save, file association, menu save, or sync command
  -> fs::sync_to_disk()
  -> disk::write_sector()
  -> virtio-blk
```

## Adding Code

### Adding a new source file

1. Put the source under the subsystem directory.
2. Add a dedicated build rule to `Makefile`.
3. Add the resulting `.o` to `OBJS`.
4. Add include paths to `INCLUDES` if the directory is new.

New `.cpp` files should keep the cross-compiler and freestanding constraints in mind: no STL, exceptions, RTTI, or libc assumptions.

### Adding a native GUI app

1. Create `apps/<name>.ogz.cpp`.
2. Implement an `OgzApp` with a private state structure no larger than 4096 bytes for the app's own state.
3. Add a build rule and object entry to `Makefile`.
4. Register the app in `kernel/kernel.cpp`.
5. Add a registration declaration and implementation.
6. Add a file association or start-menu entry if the app should be discoverable through those paths.

### Adding a shell command

For commands with shared behavior:

1. Implement a function in `shell/commands.cpp`.
2. Export it in `shell/commands.h`.
3. Dispatch it in both shell frontends.

If the command calls direct UART output, adapt or capture it in the GUI terminal.

### Changing persisted formats

Update the loader and saver together and run `make distclean` after the change. This removes `disk.img` so the system does not restore an old persisted representation.

## Read-this-next Map

For a focused reading session:

1. Start with `arch/boot.S` and `arch/linker.ld`.
2. Read `kernel/kernel.cpp` for the complete boot sequence.
3. Read `fs/fs.cpp`, `lib/settings.cpp`, `lib/assoc.cpp`, and `lib/menu.cpp`.
4. Read `apps/app.h` and `apps/registry.cpp`.
5. Read `gui/gui.cpp` and `gui/graphics.cpp`.
6. Read `shell/commands.cpp`, `shell/shell.cpp`, and `apps/terminal.ogz.cpp`.
7. Read `net/net.cpp` and `drivers/net.cpp` for networking.
8. Read `lang/csharp.cpp` and `apps/csgui.ogz.cpp` for interpreted GUI programs.
