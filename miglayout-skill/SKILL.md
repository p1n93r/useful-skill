---
name: miglayout-reference
description: Use when building Java Swing GUIs with MigLayout - need correct constraint syntax for grid layouts, docking layouts, or component positioning. Triggers when user mentions MigLayout, or when Swing layouts need flexibility beyond BorderLayout/FlowLayout.
---

# MigLayout Skill

## Overview

MigLayout is a flexible Swing layout manager using string-based constraints. Supports grid-based, docking, and absolute positioning in one API.

## Core Pattern: Three Constraint Types

```java
new MigLayout(
    "layoutConstraints",    // affects entire container
    "columnConstraints",    // defines columns: "[col1][col2]..."
    "rowConstraints"        // defines rows: "[row1][row2]..."
)
```

## Layout Modes - Pick ONE

### Grid Mode (default)

Components flow left-to-right, top-to-bottom. Use column/row constraints.

```java
// Form with right-aligned labels, growing fields
new MigLayout("fillx", "[right]rel[grow,fill]", "[]10[]");
//                         ^label  ^field grows   ^10px gap between rows
```

### Docking Mode

Components attach to edges. Simpler than BorderLayout with more control.

```java
// IDE-style layout with docking
new MigLayout("fill");  // just fill - docking handles the rest

add(toolBar, "dock north");
add(fileTree, "dock west, w 200!");  // fixed 200px width
add(editor, "dock center");
add(statusBar, "dock south");
```

**CRITICAL:** When using `dock`, do NOT use `spanx`, grid positions, or row/column constraints. Docking is independent of the grid.

## Quick Reference Tables

### Layout Constraints

| Constraint                 | Purpose                             | Example           |
| -------------------------- | ----------------------------------- | ----------------- |
| `fill` / `fillx` / `filly` | Fill container                      | `"fill"`          |
| `wrap N`                   | Auto-wrap after N components        | `"wrap 4"`        |
| `gap X Y`                  | Default gaps (horiz, vert)          | `"gap 10 5"`      |
| `insets dialog`            | Standard dialog padding             | `"insets dialog"` |
| `debug`                    | Show grid lines (development)       | `"debug"`         |
| `flowy`                    | Vertical flow instead of horizontal | `"flowy"`         |

### Column/Row Constraints

Format: `"[spec][spec]..."` - brackets define columns/rows.

| Constraint                  | Purpose                          | Example              |
| --------------------------- | -------------------------------- | -------------------- |
| `grow`                      | Column/row grows to fill space   | `"[grow]"`           |
| `fill`                      | Components fill their cell       | `"[fill]"`           |
| `right` / `center` / `left` | Default component alignment      | `"[right]"`          |
| `Npx` or `N!`               | Fixed size (N!) is non-resizable | `"[200!]"`           |
| `rel` / `related`           | Platform "related" gap           | `"[right]rel[grow]"` |
| `gap N`                     | Gap before this column/row       | `"[grow]gap 10[]"`   |

### Component Constraints

| Constraint                          | Purpose                     | Example        |
| ----------------------------------- | --------------------------- | -------------- |
| `wrap`                              | End row, wrap to next       | `"wrap"`       |
| `span X` or `span X Y`              | Span X columns, Y rows      | `"span 2"`     |
| `split N`                           | Split cell for N components | `"split 2"`    |
| `cell X Y`                          | Absolute grid position      | `"cell 2 3"`   |
| `growx` / `growy`                   | Component grows             | `"growx"`      |
| `w N` / `h N`                       | Fixed width/height          | `"w 100!"`     |
| `sg name`                           | Size group (equal sizes)    | `"sg buttons"` |
| `tag NAME`                          | Platform button ordering    | `"tag ok"`     |
| `gap left right`                    | Gap around component        | `"gap 10 20"`  |
| `dock north/south/east/west/center` | Docking mode                | `"dock north"` |

## Common Patterns

### Label-Field Form

```java
setLayout(new MigLayout("fillx", "[right]rel[grow,fill]", "[]10[]"));

add(new JLabel("Name:"), "");
add(new JTextField(), "wrap");
add(new JLabel("Email:"), "");
add(new JTextField(), "wrap");
```

### Button Bar (Platform-Correct Order) ⭐

```java
// Buttons auto-order by platform: Windows=OK Cancel, Mac=Cancel OK
// Always use 'tag' for OK/Cancel/Apply/Help/Close buttons
add(new JButton("OK"), "tag ok, sg buttons");      // sg for equal size
add(new JButton("Cancel"), "tag cancel, sg buttons");
```

**Available tags:** `ok`, `cancel`, `apply`, `help`, `close`, `next`, `previous`, `finish`, `left`, `right`

### Button Bar in Form (Skip Label Column)

```java
// Right-aligned buttons in second column with platform ordering
add(new JButton("OK"), "skip 1, split 2, tag ok, sg btn");
add(new JButton("Cancel"), "tag cancel, sg btn");
```

### Multiple Components in One Cell

```java
// Use 'split' to put multiple components in one cell
add(new JLabel("Search:"), "split 2");  // split 2 = this cell holds 2 components
add(new JTextField(), "growx, wrap");
```

### IDE Layout (Docking)

```java
setLayout(new MigLayout("fill"));

add(toolBar, "dock north");
add(fileTree, "dock west, w 200!");
add(editor, "dock center");
add(statusBar, "dock south");
```

## Unit Values

- `10` or `10px` - pixels
- `10%` - percentage of container
- `10lp` - logical pixels (scales with font)
- `pref` / `min` / `max` - component's preferred/min/max size
- `rel` / `related` - platform "related" gap
- `unrel` / `unrelated` - platform "unrelated" gap

## Common Mistakes

| Mistake                | Wrong                                  | Correct                                        |
| ---------------------- | -------------------------------------- | ---------------------------------------------- |
| Missing wrap           | Components flow forever                | Add `"wrap"` to last component per row         |
| Docking + grid mix     | `"dock north, spanx 2"`                | `"dock north"` - no grid constraints with dock |
| Wrong unit             | `"10"` (10 pixels)                     | `"10%"` for 10 percent                         |
| Button order hardcoded | Windows order on Mac                   | Use `"tag ok"` / `"tag cancel"`                |
| Gap on wrong side      | Gap between components is max, not sum | Use `rel` for platform-standard gaps           |
| Column doesn't grow    | `"[100][100]"`                         | `"[100]rel[grow,fill]"` for responsive         |

## Debugging

Add `"debug"` to layout constraints to visualize grid:

```java
new MigLayout("fill, debug");  // shows grid lines
```

## Full Reference

Complete MigLayout documentation is available in `miglayout-llms-full.txt` in this skill directory.