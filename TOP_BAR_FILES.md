# Top Bar Rendering Files

This document identifies all the files that define how the top bar is rendered in this Hyprland configuration.

## Overview

This configuration uses **QuickShell** (a QML-based shell) to render the top bar. There are two panel families available:
1. **Illogical Impulse (ii)** - The default panel family with horizontal and vertical bar options
2. **Waffle** - An alternative panel family with a different design

## Main Entry Points

### Shell Root
- **`dots/.config/quickshell/ii/shell.qml`** - Main entry point that loads the appropriate panel family based on configuration

### Panel Family Loaders
- **`dots/.config/quickshell/ii/panelFamilies/IllogicalImpulseFamily.qml`** - Loads the "ii" panel family components including bars
- **`dots/.config/quickshell/ii/panelFamilies/WaffleFamily.qml`** - Loads the "waffle" panel family components including bars
- **`dots/.config/quickshell/ii/panelFamilies/PanelLoader.qml`** - Utility component for lazy loading panels

## Illogical Impulse (ii) Bar Files

### Horizontal Bar (Default)
- **`dots/.config/quickshell/ii/modules/ii/bar/Bar.qml`** - Main horizontal bar window and container with auto-hide logic, positioning, and global shortcuts
- **`dots/.config/quickshell/ii/modules/ii/bar/BarContent.qml`** - Main content layout with three sections (left, middle, right) containing all bar widgets

### Vertical Bar (Alternative)
- **`dots/.config/quickshell/ii/modules/ii/verticalBar/VerticalBar.qml`** - Main vertical bar window (activated when `Config.options.bar.vertical` is true)
- **`dots/.config/quickshell/ii/modules/ii/verticalBar/VerticalBarContent.qml`** - Vertical bar content with top, middle, and bottom sections

### Bar Components
- **`dots/.config/quickshell/ii/modules/ii/bar/BarGroup.qml`** - Container component for grouping bar widgets
- **`dots/.config/quickshell/ii/modules/ii/bar/LeftSidebarButton.qml`** - Button for opening the left sidebar

### Weather Widget (Optional)
- **`dots/.config/quickshell/ii/modules/ii/bar/weather/WeatherBar.qml`** - Weather information display for the bar

## Waffle Bar Files

### Main Bar
- **`dots/.config/quickshell/ii/modules/waffle/bar/WaffleBar.qml`** - Main Waffle bar window with toggle shortcuts
- **`dots/.config/quickshell/ii/modules/waffle/bar/WaffleBarContent.qml`** - Content layout with three row groups (left, apps, system)

### Bar Buttons and Widgets
- **`dots/.config/quickshell/ii/modules/waffle/bar/AppButton.qml`** - Application launcher button
- **`dots/.config/quickshell/ii/modules/waffle/bar/BarButton.qml`** - Generic bar button component
- **`dots/.config/quickshell/ii/modules/waffle/bar/BarIconButton.qml`** - Icon-only bar button
- **`dots/.config/quickshell/ii/modules/waffle/bar/BarMenu.qml`** - Menu component for bar
- **`dots/.config/quickshell/ii/modules/waffle/bar/BarPopup.qml`** - Popup component for bar
- **`dots/.config/quickshell/ii/modules/waffle/bar/BarToolTip.qml`** - Tooltip component
- **`dots/.config/quickshell/ii/modules/waffle/bar/SearchButton.qml`** - Search functionality button
- **`dots/.config/quickshell/ii/modules/waffle/bar/StartButton.qml`** - Start menu button
- **`dots/.config/quickshell/ii/modules/waffle/bar/SystemButton.qml`** - System controls button
- **`dots/.config/quickshell/ii/modules/waffle/bar/TaskViewButton.qml`** - Task view/overview button
- **`dots/.config/quickshell/ii/modules/waffle/bar/TimeButton.qml`** - Clock/time display button
- **`dots/.config/quickshell/ii/modules/waffle/bar/UpdatesButton.qml`** - System updates indicator
- **`dots/.config/quickshell/ii/modules/waffle/bar/WidgetsButton.qml`** - Widgets panel toggle button

### Taskbar and Tray
- **`dots/.config/quickshell/ii/modules/waffle/bar/tasks/`** - Directory containing taskbar/window list implementation
- **`dots/.config/quickshell/ii/modules/waffle/bar/tray/`** - Directory containing system tray implementation

## Supporting Files

### Common Widgets (Used by both bar families)
- **`dots/.config/quickshell/ii/modules/common/widgets/IconAndTextToolbarButton.qml`** - Toolbar button with icon and text
- **`dots/.config/quickshell/ii/modules/common/widgets/VibrantToolbarButton.qml`** - Vibrant toolbar button style
- **`dots/.config/quickshell/ii/modules/common/widgets/ToolbarTextField.qml`** - Text field for toolbar
- **`dots/.config/quickshell/ii/modules/common/widgets/ToolbarTabButton.qml`** - Tab button for toolbar

### Waffle Look and Feel
- **`dots/.config/quickshell/ii/modules/waffle/looks/WToolbar.qml`** - Toolbar component styling
- **`dots/.config/quickshell/ii/modules/waffle/looks/WToolbarButton.qml`** - Toolbar button styling
- **`dots/.config/quickshell/ii/modules/waffle/looks/WToolbarTabBar.qml`** - Toolbar tab bar styling
- **`dots/.config/quickshell/ii/modules/waffle/looks/WToolbarIconButton.qml`** - Toolbar icon button styling
- **`dots/.config/quickshell/ii/modules/waffle/looks/WToolbarIconTabButton.qml`** - Toolbar icon tab button styling
- **`dots/.config/quickshell/ii/modules/waffle/looks/WToolbarSeparator.qml`** - Toolbar separator styling

### Global State and Services
- **`dots/.config/quickshell/ii/GlobalStates.qml`** - Global state management including `barOpen` state
- **`dots/.config/quickshell/ii/services/`** - Various services used by the bar (e.g., TrayService, Updates, etc.)

## Key Features

### Bar Features Controlled by These Files:

1. **Positioning**: Top/bottom placement, left/right for vertical bars
2. **Auto-hide**: Hover-to-show functionality with configurable delays
3. **Multi-monitor Support**: Renders on all screens or configured screen list
4. **Corner Styles**: Rounded corners (hug or float styles)
5. **Theming**: Material Design 3 color theming
6. **Widgets**:
   - Active window title
   - Workspace indicator
   - System tray
   - Clock/date
   - Battery indicator
   - Network/Bluetooth status
   - Volume/brightness controls (via scroll)
   - Media controls
   - Weather information
   - System resource usage
   - Update notifications
7. **Interactions**:
   - Toggle sidebars (left/right)
   - Keyboard shortcuts for show/hide
   - IPC commands for external control
   - Scroll to adjust brightness/volume
   - Click to open various menus

## Configuration

The bar behavior is controlled by configuration options in `Config.options`, including:
- `Config.options.panelFamily` - Select between "ii" or "waffle"
- `Config.options.bar.vertical` - Use vertical bar instead of horizontal
- `Config.options.bar.bottom` - Position bar at bottom instead of top
- `Config.options.bar.autoHide.enable` - Enable auto-hide functionality
- `Config.options.bar.showBackground` - Show/hide bar background
- `Config.options.bar.cornerStyle` - Corner style (0=hug, 1=float)
- `Config.options.waffles.bar.leftAlignApps` - Align apps left in Waffle bar

## How to Modify the Bar

1. **Change bar layout**: Edit `BarContent.qml` or `WaffleBarContent.qml`
2. **Add new widgets**: Create component in `modules/*/bar/` and add to content file
3. **Modify styling**: Edit appearance in `BarContent.qml` or respective component files
4. **Change behavior**: Edit `Bar.qml` or `WaffleBar.qml` for window-level behavior
5. **Add shortcuts**: Add GlobalShortcut or IpcHandler components to bar files
