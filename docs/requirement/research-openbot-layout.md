# OpenBot layout: research notes

Researched 9 Dec 2026 (2569) for DEC-25 and DDR-09 by the researcher agent on Haiku 5.5, from the OpenBot source on its default branch (not pinned to a commit). Raw notes in English. The repo has no desktop screenshots, so the layout was not checked visually.


OpenBot's desktop sidebar groups chats into folders, with a built-in **"Unassigned"** bucket for chats that have no folder. A "+" menu creates agents and folders. Settings, Usage, Workflows and Schedule are separate pages. Folders hold chats, not agents, and can nest three levels deep. Deleting a folder moves its contents up one level and deletes no agents. The repo has no desktop screenshots, so I did not visually verify the layout. Everything below comes from source and docs, read on the default branch as of this research (not pinned to a commit).

## 1. Sidebar, top to bottom (verified from source)

Source: `packages/ui/src/features/sidebar/Sidebar.tsx`, which renders Topbar, Search, Tabs, Nav, footer, and dialogs in that order.

- **Topbar** (`SidebarTopbar.tsx`): server name button (opens server settings), back/forward history buttons, collapse/expand toggle, and an update button when one is available.
- **Search row** (`SidebarSearch.tsx`): a "Search" field that opens global search; a "Filter chats" menu (All chats, Agents, Channels, Unread, Working, Folders); and a **"+" button** (`New agent or folder`, or `New agent, channel or folder` when channels are enabled).
  - "+" menu items: **New agent**, **New channel** (if supported), **New folder** (only if the server allows layout changes).
- **Chat tabs** (`SidebarTabs.tsx`): "All" plus user-defined tabs, which can be scoped to a folder. "Edit tabs."
- **Chat list** (`SidebarNav.tsx`, aria label "Chat list"), in render order:
  1. Pinned chats (drop hint "Drag here to pin")
  2. "Needs you" (chats waiting for an answer, approval, or takeover)
  3. "Unread"
  4. Folder sections, including the People section and the Unassigned bucket
  5. "Hidden" (paused agents, shown with a count)
  6. "Deleted channels" (only when toggled on)
- **Empty state** (`SidebarEmptyState.tsx`): "No agents yet" with a "Create your first agent" button.
- **Free-area right-click menu** (`SidebarNav.tsx`): New agent, New channel, New folder, Mark all as read, Sort chats (Manual, Recent activity, Unread in a group, Unread first in folders), Show deleted channels.
- **Footer** (`src/renderer/src/features/sidebar/WorkspaceSidebar.tsx`, `footer` prop): alert cards (storage, machine), promo cards (mobile app, Chrome extension), and a community card (Discord/X). I did not confirm the exact order within the footer.

Items: agent rows show an avatar, name, and state text (Thinking, Responded, "New reply", Waiting…). Threads can expand under an agent. Folder headers are collapsible buttons with a chevron, name, and chat count.

## 2. Folders (mostly verified)

- **Contents:** chats are assigned to folders (`agentAssignments` in the layout). The doc says folders "group chats." Verified that folders can hold folders. Not verified whether channels can go in a folder, and workflows are not in folders.
- **Nesting:** three levels maximum. `SidebarSectionHeader.tsx` uses `canHoldFolder = depth + 1 < SIDEBAR_FOLDER_LEVELS`. Doc: `docs/architecture/agents.md` § "Sidebar folders" (line 743). Nested headers read "Parent / Name" in the doc.
- **No-folder chats:** shown in the **"Unassigned"** section. Label is `sidebar.section.unassigned` = "Unassigned" (`packages/i18n/src/messages/en/sidebar.ts`). It is a real section in the default layout (`src/renderer/src/features/sidebar/sidebar-sections.ts`: `order: [people, unassigned]`). `SidebarAgentSection.tsx` line 33 shows it only when it has chats. Custom folders show even when empty.
- **Moving items:**
  - Drag and drop. Folder headers are draggable unless compact mode or a list filter is active.
  - Context menu "Move to" (`SidebarMoveToSubmenu.tsx`): lists each folder, then "Unassigned", a separator, then "New folder". Shown only if layout changes are allowed on the server.
  - Keyboard: "Move up" / "Move down" folder actions.
- **Folder actions** (`SidebarSectionHeader.tsx`): click to collapse/expand; Rename (inline editor); New folder inside (if depth allows); Move to (nest); Move up/down; Duplicate folder; Delete folder.
- **Delete:** the confirm text is "The chats and folders in this folder move up one level. No agent or channel is deleted." Chats at top level end up in Unassigned (per agents.md).

## 3. Creating an agent (verified in part)

- Entry points: "+" menu → New agent, the empty-state button, or the free-area right-click menu. All call `onCreateAgent` → `openAgentSetup()` (`WorkspaceSidebar.tsx`, `src/renderer/src/features/agents/agents-context.tsx`).
- **No folder prompt:** `src/renderer/src/features/agents/WorkspaceAgentSetup.tsx` has no reference to folders or sections (grep found none).
- **Where it lands (inferred):** with no assignment, a chat resolves to Unassigned (`sidebar-agent-order.ts` and `src/main/watch-relay-snapshot.ts`). I did not confirm its position within Unassigned.

## 4. Other pages and screens

Pages are feature folders under `src/renderer/src/features/`. Only the ones marked verified were read in source.

- **Chat / conversation** (`conversation/`): main chat area. Layout not verified.
- **Agent settings / detail** (`agents/`): docs mention "Agent settings > Advanced" (agents.md "Browser profile"). Layout not verified.
- **Workflows** (`workflows/WorkflowsPage.tsx`, `WorkflowsCanvas.tsx`): a canvas page. If the server is too old, it shows a notice ("error.workflow.serverTooOld"). Button placement not verified.
- **Schedule** (`schedule/SchedulePanel.tsx`): routines. Not inspected.
- **Usage** (`usage/AgentUsagePanel.tsx`, `UsageMachine.tsx`): not inspected beyond the file names.
- **Settings** (verified, `settings/SettingsModal.tsx`): a modal with a left tab list (`Tabs.List class="settings-modal-nav"`) and one content panel per tab. Tabs: General, Appearance, App behavior, Notifications, Voice, Keyboard, Dynamic island, Agent dock, Computer use, Profile, Billing, Referral, Mobile connect, Updates. Providers are in `ProviderSettingsSection.tsx`. A Marketplace modal is in `MarketplaceModal.tsx`.
- **Files / library** (`files/`, LibraryFolderTree): folder tree for files. Not inspected in detail.

Empty states and list-vs-grid were not verified for these pages.

## 5. Workflows (partly verified)

- **Separate page**, not inside an agent. Doc: a workflow "is not part of one agent." It is opened from the "Waypoints" button on the page rail (doc only; I did not find the rail code).
- **Saved to the host.** Tables in `src/backend/workflows/` (migration 46). Autosave 400 ms after the last edit. Up to 50 versions kept.
- **Triggers:** tables for triggers and webhook triggers exist. Doc example: "Every Monday at 9:00."
- **Picking agents:** the canvas receives an agents catalog (`WorkflowCatalogs["agents"]`), so agents are added as graph nodes. The exact picker UI was not verified.

## 6. Screenshots

- README (`https://raw.githubusercontent.com/nightly-labs/openbot/main/README.md`): no screenshots, only badges. Confirmed.
- openbot.run: no screenshots found in the page text. Confirmed via fetch.
- Repo images are store assets for mobile and the Chrome extension, not desktop. Examples (not opened):
  - https://raw.githubusercontent.com/nightly-labs/openbot/main/docs/store-assets/app-store/ipad/02-all-your-agents-side-by-side.png
  - https://raw.githubusercontent.com/nightly-labs/openbot/main/docs/store-assets/chrome-web-store/05-a-whole-team-in-your-side-panel.png

## Not found

- Desktop screenshots.
- Layout details for Usage, Schedule, Files, and agent detail pages.
- The exact "Waypoints" rail button code.
- Whether channels can go in folders.
- The exact position of a new agent within Unassigned.

## Sources

- https://github.com/nightly-labs/openbot
- https://openbot.run/
- https://raw.githubusercontent.com/nightly-labs/openbot/main/docs/architecture/agents.md (§ Sidebar folders, line 743; § Workflows, line 368)
- https://raw.githubusercontent.com/nightly-labs/openbot/main/docs/architecture/side-panel.md
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/ui/src/features/sidebar/Sidebar.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/ui/src/features/sidebar/SidebarNav.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/ui/src/features/sidebar/SidebarSearch.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/ui/src/features/sidebar/SidebarSectionHeader.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/ui/src/features/sidebar/SidebarAgentSection.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/ui/src/features/sidebar/SidebarMoveToSubmenu.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/ui/src/features/sidebar/SidebarEmptyState.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/ui/src/features/sidebar/sidebar-agent-order.ts
- https://raw.githubusercontent.com/nightly-labs/openbot/main/packages/i18n/src/messages/en/sidebar.ts
- https://raw.githubusercontent.com/nightly-labs/openbot/main/src/renderer/src/features/sidebar/sidebar-sections.ts
- https://raw.githubusercontent.com/nightly-labs/openbot/main/src/renderer/src/features/sidebar/WorkspaceSidebar.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/src/renderer/src/features/agents/WorkspaceAgentSetup.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/src/renderer/src/features/workflows/WorkflowsPage.tsx
- https://raw.githubusercontent.com/nightly-labs/openbot/main/src/renderer/src/features/settings/SettingsModal.tsx