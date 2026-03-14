---
name: flatlaf-reference
description: Use when building Java Swing GUIs with FlatLaf Look and Feel - need correct client property names, theme setup, or component styling. Triggers when user mentions FlatLaf, or when Swing apps need modern flat appearance.
---

# FlatLaf Skill

## Overview

FlatLaf is a modern Swing Look and Feel with flat design. Use `FlatClientProperties` constants for client properties - NEVER use string literals like `"FlatLaf.style"`.

## Setup

```java
import com.formdev.flatlaf.FlatLightLaf;
import com.formdev.flatlaf.FlatDarkLaf;
import com.formdev.flatlaf.FlatClientProperties;

// Setup BEFORE creating components
FlatLightLaf.setup();  // Light theme
// FlatDarkLaf.setup();  // Dark theme
```

## Critical: Use Constants, Not Strings

```java
// ❌ WRONG - String literals
button.putClientProperty("FlatLaf.style", "background: #007ACC");
button.putClientProperty("FlatLaf.styleClass", "my-button");

// ✅ CORRECT - FlatClientProperties constants
button.putClientProperty(FlatClientProperties.STYLE, "background: #007ACC");
button.putClientProperty(FlatClientProperties.STYLE_CLASS, "my-button");
```

## Quick Reference

### Common Client Properties

| Property                       | Purpose                              | Example                                                |
| ------------------------------ | ------------------------------------ | ------------------------------------------------------ |
| `STYLE`                        | CSS-like styling                     | `"background: #007ACC; foreground: white; arc: 8"`     |
| `PLACEHOLDER_TEXT`             | Gray placeholder in empty text field | `"Enter name..."`                                      |
| `BUTTON_TYPE`                  | Button style                         | `BUTTON_TYPE_ROUND_RECT`, `BUTTON_TYPE_TOOLBAR_BUTTON` |
| `OUTLINE`                      | Border color state                   | `OUTLINE_ERROR`, `OUTLINE_WARNING`, `OUTLINE_SUCCESS`  |
| `TEXT_FIELD_LEADING_ICON`      | Icon on left of text field           | `new FlatSearchIcon()`                                 |
| `TEXT_FIELD_SHOW_CLEAR_BUTTON` | Show X button to clear               | `true`                                                 |

### Button Types

```java
button.putClientProperty(FlatClientProperties.BUTTON_TYPE,
    FlatClientProperties.BUTTON_TYPE_ROUND_RECT);      // Rounded corners
button.putClientProperty(FlatClientProperties.BUTTON_TYPE,
    FlatClientProperties.BUTTON_TYPE_TOOLBAR_BUTTON);  // Borderless
button.putClientProperty(FlatClientProperties.BUTTON_TYPE,
    FlatClientProperties.BUTTON_TYPE_BORDERLESS);      // No border
```

### Text Field Features

```java
textField.putClientProperty(FlatClientProperties.PLACEHOLDER_TEXT, "Search...");
textField.putClientProperty(FlatClientProperties.TEXT_FIELD_LEADING_ICON, new FlatSearchIcon());
textField.putClientProperty(FlatClientProperties.TEXT_FIELD_SHOW_CLEAR_BUTTON, true);
```

### Password Field Reveal Button

```java
passwordField.putClientProperty(FlatClientProperties.STYLE, "showRevealButton: true");
// OR globally:
UIManager.put("PasswordField.showRevealButton", true);
```

### Tab Styles

```java
tabbedPane.putClientProperty(FlatClientProperties.TABBED_PANE_TAB_TYPE,
    FlatClientProperties.TABBED_PANE_TAB_TYPE_UNDERLINED);  // Underlined tabs
tabbedPane.putClientProperty(FlatClientProperties.TABBED_PANE_TAB_TYPE,
    FlatClientProperties.TABBED_PANE_TAB_TYPE_CARD);        // Card style
```

## Window Decorations

```java
// Enable custom title bar (FlatLaf-styled window frame)
frame.getRootPane().putClientProperty(FlatClientProperties.USE_WINDOW_DECORATIONS, true);

// Embed menu bar into title bar
frame.getRootPane().putClientProperty(FlatClientProperties.MENU_BAR_EMBEDDED, true);

// Customize title bar
frame.getRootPane().putClientProperty(FlatClientProperties.TITLE_BAR_BACKGROUND, new Color(0x007ACC));
frame.getRootPane().putClientProperty(FlatClientProperties.TITLE_BAR_FOREGROUND, Color.WHITE);
```

## Platform Button Ordering ⭐

Use `tag` with MigLayout for automatic platform-specific button order:

```java
// FlatLaf handles Windows (OK, Cancel) vs Mac (Cancel, OK) automatically
add(new JButton("OK"), "tag ok");
add(new JButton("Cancel"), "tag cancel");
```

**Available tags:** `ok`, `cancel`, `apply`, `help`, `close`, `next`, `previous`, `finish`

## Style Property Syntax

```java
button.putClientProperty(FlatClientProperties.STYLE,
    "background: #007ACC; " +
    "foreground: white; " +
    "arc: 8; " +
    "borderWidth: 0");
```

**Common style properties:**

- `background` - Background color
- `foreground` - Text color
- `arc` - Corner radius
- `borderWidth` - Border thickness
- `borderColor` - Border color

## Theme Switching

```java
// Switch at runtime
UIManager.setLookAndFeel(new FlatDarkLaf());
SwingUtilities.updateComponentTreeUI(frame);
```

## Validation States

```java
// Error state (red outline)
textField.putClientProperty(FlatClientProperties.OUTLINE, FlatClientProperties.OUTLINE_ERROR);

// Warning state (yellow outline)
textField.putClientProperty(FlatClientProperties.OUTLINE, FlatClientProperties.OUTLINE_WARNING);

// Success state (green outline)
textField.putClientProperty(FlatClientProperties.OUTLINE, FlatClientProperties.OUTLINE_SUCCESS);

// Custom color
textField.putClientProperty(FlatClientProperties.OUTLINE, "#FF0000");
```

## Common Mistakes

| Mistake                  | Wrong                                         | Correct                                  |
| ------------------------ | --------------------------------------------- | ---------------------------------------- |
| String property key      | `"FlatLaf.style"`                             | `FlatClientProperties.STYLE`             |
| Manual button ordering   | `if (isMac()) { ... }`                        | `"tag ok"` / `"tag cancel"` in MigLayout |
| Wrong window decorations | `JFrame.setDefaultLookAndFeelDecorated(true)` | `USE_WINDOW_DECORATIONS` client property |
| Wrong menu embedding     | `getRootPane().setJMenuBar()`                 | `MENU_BAR_EMBEDDED` client property      |

## Full Reference

Complete documentation available in `flatlaf-llms-full.txt` in this skill directory.