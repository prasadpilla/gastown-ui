# Gastown UI Development Plan

## Project Overview

**Gastown UI** is a desktop application built with Tauri + React that provides a visual interface for the Gas Town multi-agent orchestration system.

---

## Core Functionality Areas

### 1. Town/Workspace Management
- Town overview dashboard
- Workspace settings and configuration
- Git status and health monitoring
- Directory structure visualization
- Beads database status and sync state

### 2. Rigs Management
- Add/remove rigs (projects)
- View rig details (repo URL, branches, paths)
- Clone/manage git repositories
- Rig status indicators (synced, dirty, error)
- Access rig files and directories
- Navigate to crew workspaces

### 3. Agent Orchestration
- **Mayor Control Panel**
  - Start/stop Mayor sessions
  - View Mayor's current tasks
  - Send commands to Mayor
  - Monitor Mayor activity logs
  - View Mayor's mail inbox
  
- **Polecat Monitor**
  - List active polecats
  - View polecat work assignments
  - Spawn/terminate polecats
  - Real-time activity streaming
  - View polecat state (idle, working, stuck)
  
- **Crew Workspaces**
  - Create crew member workspaces
  - Navigate to crew directories
  - View crew assignments
  - Open crew in terminal/editor

### 4. Convoy & Work Tracking
- Create convoys with beads
- Drag-drop beads into convoys
- Visual progress tracking (completed/total)
- Timeline view of work
- Bulk operations (slings, status updates)
- Filter/search convoys
- Auto-close convoys on completion

### 5. Beads Explorer
- Browse beads by type/status
- Edit bead metadata
- Create custom bead types
- Link beads together
- Search and filter beads
- Visual relationships between beads
- View bead dependencies

### 6. Hooks & Persistence
- View all hooks (git worktrees)
- Hook status dashboard
- Browse hook file contents
- Rollback/restore hooks
- Hook health indicators
- View hook history

### 7. Terminal & Command Execution
- Integrated terminal for gastown commands
- Live command execution
- Output logging with filters
- Error highlighting
- Command history
- Quick command palette (Cmd/Ctrl+K)

### 8. Settings & Configuration
- Agent presets management
- Runtime configuration (Claude, Codex, etc.)
- Notifications settings
- Theme customization (dark/light mode)
- Keyboard shortcuts
- Town/rig level settings

---

## UX Layout Design

### Main Application Window

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ Title Bar: gastown-ui                    [⚙️ Settings] [🔔]     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                               │
│  Navigation Bar:                                                │
│  [🏠 Town]  [🏗️ Rigs]  [👥 Agents]  [🚚 Convoys]  │
│  [📦 Beads]  [🪝 Hooks]  [💻 Terminal]              │
│                                                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                               │
│  Main Content Area (switchable views)                            │
│                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                        │   │
│  │  Dynamic content based on navigation selection               │   │
│  │  - Town dashboard, rigs list, agents monitor         │   │
│  │  - Convoys, beads explorer, terminal, etc.        │   │
│  │                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                               │
├─────────────────────────────────────────────────────────────────────────────┤
│ Status Bar:                                                    │
│ Active Convoys: 3  │  Running Agents: 2  │  Sync: ✓    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Detailed Views

### Town Dashboard View

**Purpose**: Overview of workspace health and status

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Town: ~/hq                                               │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Town Health   │  │ Active Rigs  │  │ Recent Activity│    │
│  │              │  │              │  │              │    │
│  │ ● Healthy     │  │ • gastown_ui │  │ 10:23: Created│    │
│  │ Last sync:    │  │ • myproject  │  │ convoy hq-cv │    │
│  │ 2m ago       │  │              │  │              │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                               │
│  ┌───────────────────────────────────────────────────────────────────┐   │
│  │ Quick Actions                                         │   │
│  │  [📧 Prime]  [🔄 Sync]  [➕ Create Convoy]  │   │
│  └───────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### Rigs Management View

**Purpose**: Manage project rigs

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Rigs (3)                                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ gastown_ui                         ● synced          │     │
│  │ git@github.com:prasadb/gastown-ui.git             │     │
│  │ Crew: prasad                                      │     │
│  │ [👥 Crew] [🔍 Browse] [⚙️ Settings]     │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ myproject                             ● dirty          │     │
│  │ git@github.com:prasadb/myproject.git                │     │
│  │ Crew: prasad                                      │     │
│  │ [👥 Crew] [🔍 Browse] [⚙️ Settings]     │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ gastown                                    ● error          │     │
│  │ git@github.com:steveyegge/gastown.git               │     │
│  │ Crew: -                                           │     │
│  │ [👥 Crew] [⚙️ Settings] [❌ Remove]           │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                               │
│  [➕ Add Rig]                                            │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### Agents Monitor View

**Purpose**: Monitor and control Mayor and Polecats

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Agents                                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────────────┐  ┌──────────────────────┐    │
│  │ Mayor                     │  │ Active Polecats    │    │
│  │                            │  │                    │    │
│  │ ● Running (2m 15s)       │  │ furiosa (idle)     │    │
│  │ Tasks: 3 active           │  │ hq-yao            │    │
│  │                            │  │                    │    │
│  │ [📧 Prime] [📨 Mail]   │  │ blaze (working)    │    │
│  │ [🔌 Stop]                 │  │ hq-6ju            │    │
│  │                            │  │                    │    │
│  └──────────────────────────────┘  │ nuke (working)      │    │
│                                   │ hq-b79             │    │
│                                   │                    │    │
│  [➕ Spawn Polecat]             │ [➕ Spawn]         │    │
│                                   └──────────────────────┘    │
│                                                               │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │ Activity Timeline                                      │   │
│  │ 10:23: furiosa started task hq-yao              │   │
│  │ 10:21: blaze completed hq-6ju                     │   │
│  │ 10:15: nuke assigned hq-b79                     │   │
│  └───────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### Convoys View

**Purpose**: Track work convoys and progress

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Convoys (3)                                   [➕ Create]    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ hq-cv-enxgq: Setup gastown-ui project        │     │
│  │ Status: ● Active    Progress: 2/5 (40%)          │     │
│  │ Created: 2m ago                                   │     │
│  │                                                     │     │
│  │ Tasks:                                              │     │
│  │  ✓ hq-yao: Initialize Tauri template [completed]    │     │
│  │  ✓ hq-6ju: Design UX layout [completed]          │     │
│  │  ▶ hq-b79: Build workspace dashboard [in-progress]│     │
│  │  ○ hq-4rm: Implement agent orchestration [open]   │     │
│  │  ○ hq-yzd: Create beads explorer [open]            │     │
│  │                                                     │     │
│  │ [▶ Resume] [⏸ Pause] [📊 Details]            │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ hq-cv-xyz12: Fix dashboard bug            │     │
│  │ Status: ⚸ Paused    Progress: 1/3 (33%)          │     │
│  │ Created: 1h ago                                   │     │
│  └─────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### Beads Explorer View

**Purpose**: Browse and manage beads/issues

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Beads Explorer                                           │
├─────────────────────────────────────────────────────────────────────────┤
│ Filter: [Type: All ▼] [Status: Open ▼] [🔍 Search] │
├─────────────────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ hq-yao                                     [Task]    │     │
│  │ Initialize Tauri React template                   [Open]     │     │
│  │ Created: 10m ago                                P2         │     │
│  │ [✓ Complete] [✏️ Edit] [🗑️ Delete]           │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ hq-6ju                                     [Task]    │     │
│  │ Design core UX layout                            [Open]     │     │
│  │ Created: 10m ago                                P2         │     │
│  │ [✓ Complete] [✏️ Edit] [🗑️ Delete]           │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                               │
│  [➕ Create Bead]                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### Terminal View

**Purpose**: Execute gastown commands

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Gastown Terminal                           [Cmd+K: Quick Command] │
├─────────────────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ $ gt convoy status                                   │     │
│  │ 🚚 hq-cv-enxgq: Setup gastown-ui project         │     │
│  │   Status: ●                                     │     │
│  │   Progress: 0/5 (0%)                            │     │
│  │                                                     │     │
│  │ $ gt prime                                          │     │
│  │ ✓ Town context loaded                                 │     │
│  │ ✓ Beads context loaded                               │     │
│  │                                                     │     │
│  │ $ cd gastown_ui/crew/prasad                      │     │
│  │ $ npm run tauri dev                                │     │
│  │ ✓ Tauri dev server started on http://localhost:1420     │     │
│  │                                                     │     │
│  │ [▶]                                                  │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │ Command History                                     │     │
│  │ • gt convoy status hq-cv-enxgq                    │     │
│  │ • gt prime                                         │     │
│  │ • npm run tauri dev                              │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Technical Architecture

### Frontend Stack
- **Framework**: React 18 with TypeScript
- **State Management**: Zustand + Immer (from template)
- **UI Components**: Shadcn/ui (from template)
- **Styling**: TailwindCSS 4 (from template)
- **Build Tool**: Vite 6 (from template)
- **Icons**: Lucide React (from template)

### Backend (Tauri)
- **Runtime**: Tauri 2.0
- **Language**: Rust
- **System Commands**: Execute shell commands via `@tauri-apps/plugin-shell`
- **File System**: Access via `@tauri-apps/plugin-fs`
- **Storage**: Persistent state via `@tauri-apps/plugin-store`

### Gastown Integration
- **CLI Execution**: Run `gt`, `bd` commands via Tauri shell plugin
- **Data Parsing**: Parse JSON output from gastown commands
- **File Monitoring**: Watch beads databases and JSONL files
- **Tmux Integration**: Monitor agent sessions via tmux commands
- **Real-time Updates**: Poll/watch for changes in gastown workspace

---

## Data Flow

```
┌─────────────────┐    ┌─────────────────┐    ┌──────────────────┐
│   React UI   │───▶│  Tauri Rust    │───▶│  Shell Commands │
│   Frontend   │    │   Backend      │    │  (gt, bd)     │
└─────────────────┘    └─────────────────┘    └────────┬───────────┘
                                                  ▼
                                          ┌─────────────────┐
                                          │  Gastown     │
                                          │  CLI Tools    │
                                          └────────┬────────┘
                                                  ▼
                                          ┌─────────────────┐
                                          │  Beads DB    │
                                          │  JSONL Files  │
                                          │  Tmux Sessions│
                                          └─────────────────┘
```

---

## Implementation Phases

### Phase 1: Core Infrastructure
**Status**: ✅ In Progress (template cloned)

- [x] Initialize Tauri React template
- [x] Set up project structure
- [ ] Configure Tauri plugins (shell, fs, store)
- [ ] Create basic routing
- [ ] Set up state stores (Zustand)
- [ ] Implement command execution layer
- [ ] Create shell command runner utility

### Phase 2: Town & Workspace Management
**Status**: ⏳ Pending

- [ ] Town dashboard overview
- [ ] Display workspace settings
- [ ] Git status integration
- [ ] Beads database health check
- [ ] Workspace settings panel
- [ ] Sync status indicators

### Phase 3: Rigs Management
**Status**: ⏳ Pending

- [ ] Rigs list view
- [ ] Add rig functionality
- [ ] Remove rig functionality
- [ ] Rig status indicators
- [ ] Browse rig files
- [ ] Navigate to crew workspaces

### Phase 4: Agent Orchestration
**Status**: ⏳ Pending

- [ ] Agent monitor view
- [ ] Mayor control panel
- [ ] Polecat list and status
- [ ] Spawn/terminate agents
- [ ] Activity timeline
- [ ] Real-time updates

### Phase 5: Convoys & Work Tracking
**Status**: ⏳ Pending

- [ ] Convoys list view
- [ ] Create convoy form
- [ ] Bead drag-drop into convoys
- [ ] Progress tracking
- [ ] Filter/search convoys
- [ ] Auto-close detection

### Phase 6: Beads Explorer
**Status**: ⏳ Pending

- [ ] Beads list view
- [ ] Create bead form
- [ ] Edit bead metadata
- [ ] Bead type filtering
- [ ] Bead status filtering
- [ ] Search functionality

### Phase 7: Terminal & Commands
**Status**: ⏳ Pending

- [ ] Terminal component
- [ ] Command execution
- [ ] Command history
- [ ] Output logging
- [ ] Quick command palette

### Phase 8: Settings & Configuration
**Status**: ⏳ Pending

- [ ] Settings panel
- [ ] Agent configuration
- [ ] Theme toggle
- [ ] Keyboard shortcuts
- [ ] Notifications settings

### Phase 9: Polish & Refinement
**Status**: ⏳ Pending

- [ ] Error handling
- [ ] Loading states
- [ ] Empty states
- [ ] Animations and transitions
- [ ] Accessibility improvements
- [ ] Performance optimization
- [ ] Documentation

---

## Key Interactions

### Navigation
- **Tab Navigation**: Switch between views (Town, Rigs, Agents, etc.)
- **Keyboard Shortcuts**: Cmd+1-9 for quick view switching
- **Breadcrumbs**: Show current navigation path

### Status Indicators
```
● Green  = Active/Healthy/Running
● Yellow  = In Progress/Paused/Idle
● Red    = Error/Stuck
○ Gray   = Inactive/Not Started
```

### Command Palette
- **Trigger**: Cmd/Ctrl+K
- **Purpose**: Quick access to all commands
- **Features**: Fuzzy search, command history, keyboard navigation

### Drag & Drop
- **Convoys**: Drag beads into convoys
- **Prioritization**: Reorder tasks by dragging
- **Bulk Operations**: Select multiple beads, drag to convoy

### Context Menus
- **Right Click**: Context-sensitive actions per item
- **Rigs**: Add crew, browse, settings, remove
- **Beads**: Edit, complete, delete, link to convoy
- **Agents**: View logs, send mail, terminate

---

## Integration with Gastown CLI

### Command Execution Pattern

```typescript
// Tauri command invocation
import { invoke } from '@tauri-apps/api/core';

async function runCommand(command: string): Promise<CommandResult> {
  try {
    const result = await invoke('shell_execute', {
      command: `cd ~/hq && ${command}`
    });
    return parseOutput(result.stdout);
  } catch (error) {
    return { success: false, error: error.message };
  }
}
```

### Output Parsing

```typescript
// Parse JSON output from gastown commands
function parseGastownOutput(output: string): GastownData {
  const jsonMatch = output.match(/\{[\s\S]*\}/);
  if (jsonMatch) {
    return JSON.parse(jsonMatch[0]);
  }
  return null;
}
```

### Real-time Monitoring

```typescript
// Watch beads database for changes
function watchBeadsDb(dbPath: string): Observable<Bead[]> {
  return new Observable((observer) => {
    const watcher = watch(dbPath);
    watcher.on('change', () => {
      const beads = await loadBeads(dbPath);
      observer.next(beads);
    });
  });
}
```

---

## Technical Challenges & Solutions

### Challenge 1: CLI Output Parsing
**Problem**: Gastown CLI outputs mixed text/JSON

**Solution**: Use `--json` flags consistently, parse JSON responses

### Challenge 2: Real-time Updates
**Problem**: Detecting when agents complete tasks

**Solution**: Poll beads database every 5-10 seconds, watch JSONL files

### Challenge 3: Shell Command Execution
**Problem**: Running commands from desktop app

**Solution**: Tauri's shell plugin with proper error handling and timeouts

### Challenge 4: File System Access
**Problem**: Accessing beads DB outside project

**Solution**: Configure Gastown workspace path in app settings, read with Tauri FS plugin

---

## Success Criteria

### MVP (Minimum Viable Product)
- [ ] Can view town overview
- [ ] Can list and manage rigs
- [ ] Can see active agents
- [ ] Can list convoys
- [ ] Can execute basic commands
- [ ] Can create/edit beads

### Full Release
- [ ] All phases complete
- [ ] All views implemented
- [ ] Settings configurable
- [ ] Documentation complete
- [ ] Testing complete
- [ ] Performance optimized

---

## Next Steps

1. **Immediate**: Start Tauri dev server
   ```bash
   cd /Users/prasad/hq/gastown_ui/crew/prasad
   npm run tauri dev
   ```

2. **First Task**: Implement command execution layer
   - Create Tauri command invoker
   - Add shell plugin configuration
   - Test basic `gt` and `bd` commands

3. **Second Task**: Build town dashboard view
   - Create dashboard layout
   - Display workspace info
   - Add quick action buttons

4. **Track Progress**: Update convoy beads as tasks complete
   ```bash
   cd ~/hq
   bd close hq-yao  # "Command execution layer done"
   ```

---

## References

- **Gastown CLI**: https://github.com/steveyegge/gastown
- **Tauri Docs**: https://tauri.app/
- **Shadcn/ui**: https://ui.shadcn.com/
- **Zustand**: https://zustand-demo.pmnd.rs/
- **Template**: https://github.com/ZingerLittleBee/tauri-react-template

---

**Last Updated**: 2026-01-20
**Status**: Phase 1 - Template Setup Complete
