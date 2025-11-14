# CLAUDE.md - Avalonia Language Server Development Guide

**Last Updated**: 2025-11-14
**Repository**: Avalonia-ls
**Purpose**: Language Server Protocol implementation for Avalonia XAML files

This document provides comprehensive guidance for AI assistants working with the Avalonia-ls codebase.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Structure](#architecture--structure)
3. [Development Setup](#development-setup)
4. [Key Components & Files](#key-components--files)
5. [Development Workflows](#development-workflows)
6. [Code Conventions](#code-conventions)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What is Avalonia-ls?

Avalonia-ls is a standalone Language Server Protocol (LSP) implementation for Avalonia XAML (`.axaml`) files, designed for lightweight editors like Neovim and Helix. It provides:

- **IntelliSense/Completions**: Context-aware XAML element and attribute completions
- **XAML Formatting**: Integration with XAML Styler for code formatting
- **Live Preview**: Browser and terminal-based XAML preview capabilities
- **Metadata-Driven**: Uses compiled assembly metadata for accurate completions

### Technology Stack

- **Language**: C# (.NET 9.0)
- **LSP Framework**: OmniSharp.Extensions.LanguageServer (v0.19.7)
- **Build Tool**: Just (command runner)
- **Logging**: Serilog
- **Preview**: Avalonia Remote Protocol, Terminal.Gui, ImageSharp

### Key Features

1. **Language Server**: Provides LSP features for `.axaml` files
2. **Solution Parser**: Generates metadata from .NET projects for completions
3. **XAML Styler**: Formats XAML code according to style rules
4. **Preview Tool**: Live visual preview in browser or terminal

---

## Architecture & Structure

### Repository Layout

```
/home/user/Avalonia-ls/
├── src/
│   ├── AvaloniaLSP/                    # Language Server implementation
│   │   ├── AvaloniaLanguageServer/     # Main LSP project
│   │   │   ├── Handlers/               # LSP request handlers
│   │   │   ├── Models/                 # Data models (Workspace, ProjectInfo)
│   │   │   ├── Services/               # Core services (BufferService)
│   │   │   ├── Utilities/              # Helper utilities
│   │   │   └── Program.cs              # Entry point
│   │   └── AvaloniaLSP.sln            # Solution file
│   │
│   ├── AvaloniaPreview/                # XAML preview application
│   │   ├── Program.cs                  # Entry point
│   │   ├── BsonProtocol.cs            # Avalonia Remote Protocol
│   │   └── TerminalGui.cs             # Terminal rendering
│   │
│   ├── AvaloniaVS/                     # Git submodule (AvaloniaUI/AvaloniaVS)
│   │   └── Avalonia.Ide.CompletionEngine/
│   │
│   ├── SolutionParser/                 # Git submodule (AvaloniaUI/SolutionParser)
│   │   └── SolutionParser.csproj
│   │
│   └── XamlStyler/                     # Git submodule (Eugenenoble2005/XamlStyler)
│       └── src/XamlStyler.Console/
│
├── bin/                                # Build output (gitignored)
├── justfile                            # Build automation
├── README.md                           # User documentation
└── .gitmodules                         # Submodule configuration
```

### Project Components

#### 1. AvaloniaLanguageServer (`src/AvaloniaLSP/AvaloniaLanguageServer/`)

**Purpose**: Core LSP server that communicates via stdio with editor clients

**Key Files**:
- `Program.cs`: Entry point, configures LSP server with handlers
- `Handlers/CompletionHandler.cs`: Provides autocomplete functionality
- `Handlers/TextDocumentSyncHandler.cs`: Manages document lifecycle (open/close/change/save)
- `Handlers/HoverHandler.cs`: Provides hover information
- `Models/Workspace.cs`: Central workspace management, loads metadata
- `Models/ProjectInfo.cs`: Finds and loads .csproj/.fsproj files
- `Models/Solution.cs`: Data structures for solution metadata (JSON deserialization)
- `Services/BufferService.cs`: Thread-safe text buffer management with incremental updates
- `Utilities/Utils.cs`: URI conversion, fire-and-forget task helpers

**Dependencies**:
- OmniSharp.Extensions.LanguageProtocol
- OmniSharp.Extensions.LanguageServer
- Microsoft.VisualStudio.LanguageServer.Protocol
- Serilog (logging to `Logs/AvaloniaLanguageServer.log`)
- Avalonia.Ide.CompletionEngine (from AvaloniaVS submodule)

**Output**: `avalonia-ls` executable

#### 2. AvaloniaPreview (`src/AvaloniaPreview/`)

**Purpose**: Live XAML preview in browser or terminal

**Key Files**:
- `Program.cs`: Entry point, argument parsing (--file, --port, --target, --exe)
- `BsonProtocol.cs`: Implements Avalonia Remote Protocol communication
- `TerminalGui.cs`: Terminal-based preview rendering (experimental)
- `IOCTL.cs`: System-level I/O controls for terminal

**Features**:
- Browser preview via HTTP server
- Terminal preview for kitty, ghostty, wezterm
- Uses Avalonia Remote Protocol for rendering
- Supports both executable and class library projects

**Output**: `avalonia-preview` executable

#### 3. External Submodules

**AvaloniaVS** (`src/AvaloniaVS/`):
- URL: https://github.com/AvaloniaUI/AvaloniaVS.git
- Provides: `Avalonia.Ide.CompletionEngine` and metadata provider
- Used for: Parsing XAML and generating completions

**SolutionParser** (`src/SolutionParser/`):
- URL: https://github.com/AvaloniaUI/SolutionParser/
- Provides: Metadata generation tool
- Output: `avalonia-solution-parser` executable
- Generates JSON metadata files in temp directory for completion engine

**XamlStyler** (`src/XamlStyler/`):
- URL: https://github.com/Eugenenoble2005/XamlStyler
- Provides: XAML formatting
- Output: `xaml-styler` executable

---

## Development Setup

### Prerequisites

1. **.NET SDK 9.0** - Required for building all projects
2. **Just** - Command runner for build automation (`cargo install just` or `brew install just`)
3. **Git** - For cloning and submodule management
4. **Nushell (nu)** - Used in installation scripts (optional for building)

### Initial Setup

```bash
# Clone with submodules (CRITICAL!)
git clone https://github.com/eugenenoble2005/avalonia-ls.git --recursive
cd avalonia-ls

# If you forgot --recursive, initialize submodules:
git submodule update --init --recursive

# Build all components
just build

# Install to ~/.local (adds to PATH)
just install
```

### Build Commands

```bash
# Build all components
just build

# Install (Unix)
just install-unix

# Install (Windows)
just install-windows

# Interactive installer
just install

# Uninstall
just uninstall
```

### Build Output Structure

```
bin/
├── lsp/                  # AvaloniaLanguageServer
├── solution-parser/      # SolutionParser
├── xaml-styler/         # XamlStyler.Console
└── avalonia-preview/    # AvaloniaPreview
```

### Installation Locations

- **Binaries**: `~/.local/share/avalonia-ls/`
- **Executables**: `~/.local/bin/` (wrapper scripts)
  - `avalonia-ls`
  - `avalonia-solution-parser`
  - `xaml-styler`
  - `avalonia-preview`

---

## Key Components & Files

### Critical Files for Understanding the Codebase

#### 1. Entry Points

**Language Server**: `src/AvaloniaLSP/AvaloniaLanguageServer/Program.cs`
```csharp
// Configures LSP server with:
// - Stdio communication
// - Serilog file logging (Error level)
// - Document selector: **/*.axaml
// - Handlers: Completion, TextDocumentSync, Hover
```

**Preview**: `src/AvaloniaPreview/Program.cs`
```csharp
// Command-line args:
// --file <path>      : AXAML file to preview
// --port <number>    : HTTP port (default: 5000)
// --target <browser|terminal> : Output target
// --exe <path>       : Executable project path for class libraries
```

#### 2. LSP Handlers

**CompletionHandler** (`src/AvaloniaLSP/AvaloniaLanguageServer/Handlers/CompletionHandler.cs`):
- Provides IntelliSense completions
- Uses `MetadataReader` from Avalonia.Ide.CompletionEngine
- Returns CompletionList with XAML elements and attributes

**TextDocumentSyncHandler** (`src/AvaloniaLSP/AvaloniaLanguageServer/Handlers/TextDocumentSyncHandler.cs`):
- Handles document lifecycle: open, close, change, save
- Supports incremental and full synchronization
- Initializes workspace on first document open
- Updates BufferService with text changes

**HoverHandler** (`src/AvaloniaLSP/AvaloniaLanguageServer/Handlers/HoverHandler.cs`):
- Provides hover tooltips for XAML elements

#### 3. Core Models

**Workspace** (`src/AvaloniaLSP/AvaloniaLanguageServer/Models/Workspace.cs`):
- Singleton pattern for workspace management
- Loads solution metadata from temp directory: `Path.GetTempPath() + projectDirectory + ".json"`
- Integrates MetadataReader for completions
- Manages BufferService for text buffers

**ProjectInfo** (`src/AvaloniaLSP/AvaloniaLanguageServer/Models/ProjectInfo.cs`):
- Finds .csproj/.fsproj files from document path
- Locates assembly paths in `bin/Debug/{targetFramework}/`
- Provides project directory context

**Solution** (`src/AvaloniaLSP/AvaloniaLanguageServer/Models/Solution.cs`):
- Data classes for JSON deserialization
- Classes: SolutionData, Project, ProjectFile
- Matches schema generated by SolutionParser

#### 4. Services

**BufferService** (`src/AvaloniaLSP/AvaloniaLanguageServer/Services/BufferService.cs`):
- Thread-safe text buffer management (ConcurrentDictionary)
- Supports incremental text changes via splicing
- Methods:
  - `UpdateBuffer()`: Full text replacement
  - `UpdateBufferIncremental()`: Applies TextDocumentContentChangeEvent
  - `GetText()`: Retrieves current buffer content

#### 5. Build System

**justfile**:
```just
# Build all components
build:
    mkdir -p bin/lsp
    dotnet build src/AvaloniaLSP/AvaloniaLanguageServer --output bin/lsp
    mkdir -p bin/solution-parser
    dotnet build src/SolutionParser/SolutionParser.csproj --output bin/solution-parser
    mkdir -p bin/xaml-styler
    dotnet build src/XamlStyler/src/XamlStyler.Console/XamlStyler.Console.csproj --output bin/xaml-styler
    mkdir -p bin/avalonia-preview
    dotnet build src/AvaloniaPreview --output bin/avalonia-preview
```

---

## Development Workflows

### How Completions Work

1. **Setup Phase** (User runs once per project):
   ```bash
   cd my-avalonia-project
   avalonia-solution-parser .  # Generates metadata JSON in temp dir
   dotnet build                # Compiles assemblies
   ```

2. **Editor Launch**:
   - Editor opens `.axaml` file
   - Editor launches `avalonia-ls` via LSP client

3. **Initialization**:
   - `TextDocumentSyncHandler.Handle(DocumentOpenedParams)` called
   - Initializes `Workspace` singleton
   - `ProjectInfo.GetProjectPath()` finds `.csproj`/`.fsproj`
   - `Workspace.LoadSolution()` reads metadata JSON from temp directory
   - `MetadataReader` initialized with assembly paths

4. **Completion Request**:
   - User types in `.axaml` file
   - Editor sends `textDocument/completion` request
   - `CompletionHandler.Handle()` called
   - Uses `MetadataReader` to get completions for cursor position
   - Returns CompletionList to editor

### How Preview Works

1. **User runs**:
   ```bash
   avalonia-preview --file MyView.axaml
   ```

2. **Metadata Loading**:
   - Finds project using `ProjectInfo`
   - Loads solution metadata from temp directory
   - Locates compiled assemblies

3. **Preview Launch**:
   - **Browser mode**: Starts HTTP server, opens browser tab
   - **Terminal mode**: Uses Terminal.Gui to render in terminal
   - Establishes Avalonia Remote Protocol connection
   - Renders XAML preview in real-time

### Development Cycle

```bash
# 1. Make changes to source code
# 2. Build
just build

# 3. Test manually (if needed)
cd test-project
avalonia-solution-parser .
dotnet build
# Launch editor with avalonia-ls

# 4. Install for system-wide testing
just install

# 5. Commit changes
git add .
git commit -m "Description of changes"
git push origin branch-name
```

---

## Code Conventions

### C# Style

- **Target Framework**: .NET 9.0
- **Nullable Reference Types**: Enabled (implicit in .NET 9.0)
- **Global Usings**: Defined in `GlobalUsings.cs`
- **Logging**: Use Serilog, minimum level Error
- **Async/Await**: Use for I/O operations

### File Organization

- **Handlers**: LSP request handlers in `Handlers/` directory
- **Models**: Data structures in `Models/` directory
- **Services**: Stateful services in `Services/` directory
- **Utilities**: Helper functions in `Utilities/` directory

### Naming Conventions

- **Classes**: PascalCase (e.g., `CompletionHandler`)
- **Methods**: PascalCase (e.g., `LoadSolution()`)
- **Private fields**: camelCase (e.g., `_workspace`)
- **Properties**: PascalCase (e.g., `ProjectPath`)

### Thread Safety

- **BufferService**: Uses `ConcurrentDictionary` for thread-safe operations
- **Workspace**: Singleton pattern, initialized once per session
- **Handlers**: Can be called concurrently, avoid shared mutable state

### Error Handling

- **Logging**: Log errors with Serilog at Error level
- **Exceptions**: Catch and log, return empty results rather than crashing
- **Null Safety**: Use null-conditional operators and null-coalescing

---

## Common Tasks

### Adding a New LSP Handler

1. **Create handler class** in `src/AvaloniaLSP/AvaloniaLanguageServer/Handlers/`:
   ```csharp
   public class MyNewHandler : IJsonRpcRequestHandler<MyParams, MyResult>
   {
       private readonly ILanguageServerFacade _router;

       public MyNewHandler(ILanguageServerFacade router)
       {
           _router = router;
       }

       public Task<MyResult> Handle(MyParams request, CancellationToken token)
       {
           // Implementation
       }
   }
   ```

2. **Register handler** in `Program.cs`:
   ```csharp
   .WithHandler<MyNewHandler>()
   ```

3. **Build and test**:
   ```bash
   just build
   just install
   ```

### Modifying Completion Logic

1. **Location**: `src/AvaloniaLSP/AvaloniaLanguageServer/Handlers/CompletionHandler.cs`
2. **Key method**: `Handle(CompletionParams request, CancellationToken token)`
3. **Completion engine**: Uses `MetadataReader` from Avalonia.Ide.CompletionEngine
4. **Testing**: Requires metadata generation and build of test project

### Adding Preview Features

1. **Location**: `src/AvaloniaPreview/Program.cs`
2. **Protocol**: `BsonProtocol.cs` implements Avalonia Remote Protocol
3. **Terminal rendering**: `TerminalGui.cs` for terminal-based preview
4. **Testing**: Requires Avalonia project with `.axaml` files

### Updating Submodules

```bash
# Update to latest commits
git submodule update --remote

# Update specific submodule
git submodule update --remote src/AvaloniaVS

# Commit submodule updates
git add src/AvaloniaVS src/SolutionParser src/XamlStyler
git commit -m "Update submodules"
```

### Debugging the Language Server

1. **Enable verbose logging** in `Program.cs`:
   ```csharp
   .MinimumLevel.Debug()  // Change from Error
   ```

2. **Check log file**:
   ```bash
   tail -f ~/.local/share/avalonia-ls/lsp/Logs/AvaloniaLanguageServer.log
   ```

3. **Editor LSP logs**: Check editor-specific LSP logs (e.g., `:LspLog` in Neovim)

### Working with Multi-Project Solutions

**Context**: Recent commit message indicates work on multi-project solutions

**Key areas**:
- `Models/Workspace.cs`: Solution metadata loading
- `Models/ProjectInfo.cs`: Project discovery
- `Models/Solution.cs`: Solution data structures

**Testing**:
1. Create test solution with multiple projects
2. Run `avalonia-solution-parser` in solution root
3. Check generated metadata JSON files
4. Test completions in each project

---

## Troubleshooting

### Completions Not Working

**Symptoms**: No IntelliSense suggestions in `.axaml` files

**Checklist**:
1. Did you run `avalonia-solution-parser .` in the project directory?
   - Check for metadata JSON in temp directory: `ls /tmp/*.json` (Linux)
2. Did you run `dotnet build` to compile assemblies?
   - Verify assemblies exist: `ls bin/Debug/net*/`
3. Is the LSP server running?
   - Check editor LSP status
   - Check log file for errors
4. Is the `.csproj` file accessible?
   - `ProjectInfo.GetProjectPath()` searches upward from file location

**Fix**:
```bash
cd your-avalonia-project
avalonia-solution-parser .
dotnet build
# Restart editor or reload LSP
```

### Preview Not Loading

**Symptoms**: `avalonia-preview` fails to start or shows errors

**Checklist**:
1. Is metadata generated and project built? (same as completions)
2. For class libraries: Did you specify `--exe` flag?
   ```bash
   avalonia-preview --file MyView.axaml --exe path/to/ExecutableProject.csproj
   ```
3. Is the XAML file path correct?
4. Check for port conflicts (default: 5000)

**Fix**:
```bash
# Use different port
avalonia-preview --file MyView.axaml --port 5001
```

### Build Failures

**Symptoms**: `just build` fails

**Common causes**:
1. **Submodules not initialized**:
   ```bash
   git submodule update --init --recursive
   ```
2. **.NET SDK version mismatch**: Requires .NET 9.0
   ```bash
   dotnet --version  # Should be 9.x
   ```
3. **Missing dependencies**: Restore NuGet packages
   ```bash
   dotnet restore src/AvaloniaLSP/AvaloniaLSP.sln
   ```

### Editor Integration Issues

**Symptoms**: Editor doesn't launch `avalonia-ls`

**Checklist**:
1. Is `avalonia-ls` in PATH?
   ```bash
   which avalonia-ls
   ```
2. Is `.local/bin` in PATH?
   ```bash
   echo $PATH | grep ".local/bin"
   ```
3. Is LSP client configured correctly?
   - **Helix**: Check `languages.toml`
   - **Neovim**: Check LSP configuration in `init.lua`/`init.vim`

**Fix**:
```bash
# Add to PATH (add to .bashrc or .zshrc)
export PATH="$HOME/.local/bin:$PATH"
```

### Logging and Diagnostics

**Language Server Log**:
```bash
# Default location
~/.local/share/avalonia-ls/lsp/Logs/AvaloniaLanguageServer.log

# Watch in real-time
tail -f ~/.local/share/avalonia-ls/lsp/Logs/AvaloniaLanguageServer.log
```

**Increase Log Verbosity**: Edit `src/AvaloniaLSP/AvaloniaLanguageServer/Program.cs`:
```csharp
.MinimumLevel.Debug()  // Or .Verbose()
```

---

## Architecture Notes for AI Assistants

### Metadata Flow

```
User Project
    ↓
avalonia-solution-parser (generates JSON metadata)
    ↓
/tmp/{project}.json (solution metadata)
    ↓
Workspace.LoadSolution() (reads metadata)
    ↓
MetadataReader (from CompletionEngine, reads assemblies)
    ↓
CompletionHandler (provides IntelliSense)
```

### Text Synchronization

```
Editor
    ↓
textDocument/didOpen → TextDocumentSyncHandler
    ↓
BufferService.UpdateBuffer() (full text)
    ↓
textDocument/didChange → TextDocumentSyncHandler
    ↓
BufferService.UpdateBufferIncremental() (incremental edits)
```

### Dependencies Between Components

- **Language Server** depends on **CompletionEngine** (from AvaloniaVS submodule)
- **Completions** depend on **SolutionParser** output (metadata JSON)
- **Preview** depends on **Language Server models** (shared ProjectInfo, Solution)
- All tools depend on **compiled assemblies** from `dotnet build`

### State Management

- **Workspace**: Singleton, initialized on first document open
- **BufferService**: Shared service for all open documents
- **MetadataReader**: Initialized per workspace, reused for all completions
- **Handlers**: Stateless request handlers, use shared services

### Performance Considerations

- **Incremental sync**: Reduces text transfer and processing
- **Metadata caching**: MetadataReader loads assemblies once
- **Concurrent dictionary**: BufferService handles concurrent document edits
- **Async/await**: Non-blocking I/O operations

---

## Recent Development Activity

Based on recent commits:

1. **Multi-project solution support** (`a695299`):
   - Working on fixing issues with multi-project solutions
   - Likely involves `Workspace.cs` and `Solution.cs`

2. **Justfile modifications** (`8e2383b`, `8cce425`):
   - Custom setup modifications
   - Check `justfile` for changes

3. **Executable flag for preview** (`5bf02bb`):
   - Added `--exe` flag to specify executable projects
   - For class library AXAML files that need an executable context

---

## Best Practices for AI Assistants

1. **Always check submodules**: Ensure submodules are initialized before building
2. **Understand metadata flow**: Most features depend on generated metadata
3. **Test with real projects**: Create test Avalonia projects for validation
4. **Check logs**: Language server logs errors to file, not stdout
5. **Thread safety**: Be careful with shared state (Workspace, BufferService)
6. **LSP protocol**: Follow OmniSharp patterns for new handlers
7. **Build before push**: Always run `just build` to verify compilation
8. **Update CLAUDE.md**: Keep this file updated with architectural changes

---

## Useful Commands Reference

```bash
# Building
just build                    # Build all components
just install                  # Install to ~/.local
just uninstall               # Remove installation

# Git
git submodule update --init --recursive  # Initialize submodules
git submodule update --remote           # Update submodules

# Testing (manual)
avalonia-solution-parser .              # Generate metadata
dotnet build                            # Build project
avalonia-ls                             # Launch language server
avalonia-preview --file MyView.axaml    # Preview XAML

# Debugging
tail -f ~/.local/share/avalonia-ls/lsp/Logs/AvaloniaLanguageServer.log
which avalonia-ls
dotnet --version
```

---

## Contact and Resources

- **Repository**: https://github.com/eugenenoble2005/avalonia-ls
- **AvaloniaUI**: https://avaloniaui.net/
- **LSP Specification**: https://microsoft.github.io/language-server-protocol/
- **OmniSharp**: https://github.com/OmniSharp/csharp-language-server-protocol

---

**Note for AI Assistants**: This document should be updated whenever significant architectural changes are made to the codebase. When modifying core components, verify this documentation remains accurate.
