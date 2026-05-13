# Timeline App — Product Spec

A local-first timeline tool for structuring a video game's story and world. Single-user, no backend, no accounts. Data persists to JSON files the user owns.

## Stack
- Vite + React + TypeScript
- Tailwind CSS for styling
- D3.js for timeline rendering (zoom, pan, drag)
- Zustand for state management
- JSON files for persistence (File System Access API where available, download/upload fallback)
- No backend, no database, no authentication

## Data Model

```typescript
Project {
  id, name, description, createdAt, updatedAt
  calendar: Calendar
  eras: Era[]
  timelines: Timeline[]
  events: Event[]
  characters: Character[]
  locations: Location[]
  tags: Tag[]
}

Calendar {
  monthsPerYear: number
  monthNames: string[]
  monthLengths: number[]   // days per month
  daysPerWeek: number
  weekdayNames: string[]
  eraLabels: { past: string, future: string }  // e.g. "BCE" / "CE"
  hoursPerDay: number      // default 24
}

Era {
  id, name, startDate, endDate, color, backgroundImage?, description
}

Timeline {
  id, name, description, displayMode: 'timescale' | 'list'
  lanes: Lane[]            // 1–4 lanes
  visibleEras: string[]    // era IDs to show
}

Lane {
  id, name, color
}

Event {
  id, title, description (markdown)
  startDate: GameDate
  endDate?: GameDate
  timelineId, laneId
  color, icon?, image?
  tags: string[]           // tag IDs
  characterIds: string[]   // entity links
  locationIds: string[]
  customFields: Record<string, string>
}

GameDate {
  year: number             // can be negative for past era
  month?: number           // 1-indexed
  day?: number
  hour?: number
  minute?: number
}

Character {
  id, name, description, image?
  birthDate?: GameDate
  deathDate?: GameDate
}

Location {
  id, name, description, image?
  parentLocationId?: string  // for nesting
}

Tag {
  id, name, color
}
```

## Feature Scope — V1 (build in this order)

1. **Project shell**: create project, save/load to JSON, project list view
2. **Custom calendar editor**: configure months, weekdays, era labels
3. **Eras**: create named time bands with colors
4. **Single timeline, timescale view**: events plotted proportionally on a horizontal axis with D3, pan and zoom
5. **Events CRUD**: create/edit/delete with title, dates, description, color, image
6. **List view toggle**: same events, stacked sequentially with equal spacing
7. **Parallel lanes**: up to 4 horizontal tracks on one timeline
8. **Multiple timelines per project**: switch between them
9. **Characters and locations**: simple profiles, linkable to events
10. **Auto-calculated character ages**: when a character with a birthDate is linked to an event, display age
11. **Tags + filtering**: filter visible events by tag, character, location, era
12. **Search**: full-text search across event titles and descriptions
13. **JSON export/import**: download project as .json, upload to restore

## V2 / Later
- Narrative-order view (story sequence ≠ chronological)
- Story-structure templates (Hero's Journey, etc.)
- Map-linked view (upload image, drop pins, link to events)
- Custom event-type templates with required fields
- Markdown rendering in descriptions

## Out of Scope
- Real-time multi-user collaboration
- Authentication
- Animated era backgrounds
- Custom CSS theming
- Moon phases, leap year rules
- Multiple parallel calendars

## Design Principles
- **Local-first**: never blocks on network, never loses data to a server outage
- **Keyboard-friendly**: arrow keys to navigate events, Cmd+S to save, / to search
- **Fast**: 1000+ events should render without lag (virtualize the timeline)
- **Forgiving**: undo/redo, autosave to localStorage every 10 seconds as backup
- **Discoverable**: every feature reachable through the visible UI, no hidden shortcuts required

## File Layout
```
/src
  /components       UI components
  /views            Timeline view, list view, editor panels
  /store            Zustand store
  /lib              date math, serialization, D3 helpers
  /types            TypeScript types matching data model above
  App.tsx
  main.tsx
/public
index.html
package.json
vite.config.ts
tailwind.config.js
tsconfig.json
SPEC.md             this file
README.md
```
