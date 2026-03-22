# iOS UI Design Resources for WileyAnalytics

A curated collection of Apple-provided and community design resources for building a polished, professional iOS analytics app.

---

## Table of Contents

- [Apple Design Resources (Official)](#apple-design-resources-official)
- [Design System & Components](#design-system--components)
- [Data Visualization & Charts](#data-visualization--charts)
- [Typography & Color](#typography--color)
- [Icons & Imagery](#icons--imagery)
- [Layout Patterns for Analytics Apps](#layout-patterns-for-analytics-apps)
- [Prototyping Tools](#prototyping-tools)
- [Sample Apps to Study](#sample-apps-to-study)
- [Accessibility](#accessibility)
- [Recommended Learning Path](#recommended-learning-path)

---

## Apple Design Resources (Official)

### 1. Human Interface Guidelines (HIG)

The single most important design resource for any iOS app.

- **URL:** [developer.apple.com/design/human-interface-guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- **Key Sections for Analytics Apps:**
  - [Charts](https://developer.apple.com/design/human-interface-guidelines/charts) - Best practices for data visualization
  - [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) - Grid systems, margins, safe areas
  - [Color](https://developer.apple.com/design/human-interface-guidelines/color) - Semantic colors, dark mode, accessibility
  - [Typography](https://developer.apple.com/design/human-interface-guidelines/typography) - Dynamic Type, font weights
  - [Navigation](https://developer.apple.com/design/human-interface-guidelines/tab-bars) - Tab bars, sidebars, navigation bars
  - [Lists and Tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables) - Data display patterns

### 2. Apple Design Resources for Figma/Sketch

Pre-built UI kits with every standard iOS component.

- **Figma:** [Apple Design Resources - Figma](https://developer.apple.com/design/resources/#ios-apps)
- **Sketch:** [Apple Design Resources - Sketch](https://developer.apple.com/design/resources/#ios-apps)
- **What's Included:**
  - All standard UIKit/SwiftUI controls (buttons, text fields, switches, etc.)
  - Navigation bars, tab bars, toolbars
  - System colors and typography styles
  - Device frames (iPhone, iPad)
  - Dark mode variants of every component

### 3. SF Symbols

5,000+ built-in icons that scale with Dynamic Type and match system font weight.

- **URL:** [developer.apple.com/sf-symbols](https://developer.apple.com/sf-symbols/)
- **Download:** SF Symbols app (macOS only)
- **Analytics-Relevant Icons:**
  - `chart.bar` / `chart.bar.fill` - Bar charts
  - `chart.line.uptrend.xyaxis` - Line charts / trends
  - `chart.pie` / `chart.pie.fill` - Pie charts
  - `arrow.up.right` / `arrow.down.right` - Trend indicators
  - `gauge` / `gauge.with.needle` - Gauges / KPIs
  - `tablecells` - Data tables
  - `slider.horizontal.3` - Filters
  - `calendar` - Date ranges
  - `magnifyingglass` - Search
  - `square.and.arrow.up` - Export/Share
  - `doc.text` - Reports
  - `person.2` / `person.3` - User segments
  - `dollarsign.circle` - Revenue metrics
  - `clock` / `clock.arrow.circlepath` - Time-based data

---

## Design System & Components

### SwiftUI Built-in Components for Analytics

SwiftUI provides these out of the box — no third-party libraries needed:

| Component | Use in WileyAnalytics | SwiftUI View |
|-----------|----------------------|--------------|
| **Tab Bar** | Main navigation (Dashboard, Reports, Settings) | `TabView` |
| **Sidebar** | iPad/Mac category navigation | `NavigationSplitView` |
| **Cards** | KPI summary cards | `GroupBox` or custom `RoundedRectangle` |
| **Lists** | Data tables, report lists | `List` with sections |
| **Charts** | Bar, line, pie, area charts | `Chart` (Swift Charts) |
| **Segmented Control** | Time period selector (Day/Week/Month) | `Picker(.segmented)` |
| **Date Picker** | Date range filtering | `DatePicker` |
| **Search Bar** | Search reports/data | `.searchable()` modifier |
| **Pull to Refresh** | Reload dashboard data | `.refreshable()` modifier |
| **Sheets** | Detail views, filters | `.sheet()` modifier |
| **Gauge** | KPI progress indicators | `Gauge` |

### Recommended Dashboard Layout Patterns

**Pattern 1: KPI Cards + Chart (iPhone)**
```
┌─────────────────────────┐
│  Navigation Bar         │
├────────────┬────────────┤
│  Revenue   │  Users     │
│  $12.4K    │  1,234     │
│  ▲ 12%     │  ▲ 8%      │
├────────────┴────────────┤
│                         │
│  ┌─────────────────┐    │
│  │  Line Chart      │    │
│  │  Revenue Trend   │    │
│  └─────────────────┘    │
│                         │
├─────────────────────────┤
│  Recent Activity List   │
│  • Item 1               │
│  • Item 2               │
│  • Item 3               │
├─────────────────────────┤
│  Tab Bar                │
└─────────────────────────┘
```

**Pattern 2: Sidebar + Detail (iPad)**
```
┌──────────┬──────────────────────────┐
│ Sidebar  │  Dashboard Content       │
│          │                          │
│ Overview │  ┌──────┐ ┌──────┐      │
│ Revenue  │  │ KPI  │ │ KPI  │      │
│ Users    │  └──────┘ └──────┘      │
│ Reports  │                          │
│ Settings │  ┌──────────────────┐    │
│          │  │  Chart           │    │
│          │  └──────────────────┘    │
└──────────┴──────────────────────────┘
```

---

## Data Visualization & Charts

### Swift Charts (Apple's Native Framework)

The best choice for WileyAnalytics — native, performant, accessible.

- **Documentation:** [developer.apple.com/documentation/charts](https://developer.apple.com/documentation/charts)
- **WWDC Sessions:**
  - [Hello Swift Charts (WWDC22)](https://developer.apple.com/videos/play/wwdc2022/10136/) - Getting started
  - [Swift Charts: Raise the Bar (WWDC22)](https://developer.apple.com/videos/play/wwdc2022/10137/) - Advanced customization
  - [Design an Effective Chart (WWDC22)](https://developer.apple.com/videos/play/wwdc2022/110340/) - Design principles
  - [Design App Experiences with Charts (WWDC22)](https://developer.apple.com/videos/play/wwdc2022/110342/) - UX best practices

**Chart Types Available:**
- `BarMark` - Revenue by category, comparisons
- `LineMark` - Trends over time, growth rates
- `AreaMark` - Cumulative metrics, ranges
- `PointMark` - Scatter plots, correlations
- `RectangleMark` - Heatmaps, calendars
- `RuleMark` - Threshold lines, averages, targets
- `SectorMark` - Pie/donut charts (iOS 17+)

**In This Repo:**
- `02-sample-code/apple-sample-code/ui-components/VisualizingYourAppsData/` - Complete chart cookbook
- `02-sample-code/apple-sample-code/ui-components/sample-food-truck/` - Real-world charts in context

### Chart Design Best Practices for Analytics

1. **Use semantic colors** - `Color.accentColor`, `.red`, `.green` for up/down trends
2. **Add context** - Show comparison period, percentage change, targets
3. **Interactive** - Allow tap/hover to see exact values
4. **Responsive** - Charts should resize for iPhone vs iPad
5. **Accessible** - Use `accessibilityLabel` for VoiceOver chart descriptions

---

## Typography & Color

### Recommended Type Scale for Analytics

| Element | Style | SwiftUI |
|---------|-------|---------|
| Screen Title | Large Title, Bold | `.font(.largeTitle).bold()` |
| Section Header | Title 3, Semibold | `.font(.title3).fontWeight(.semibold)` |
| KPI Value | Title, Bold | `.font(.title).bold()` |
| KPI Label | Subheadline | `.font(.subheadline)` |
| Chart Axis Labels | Caption | `.font(.caption)` |
| Body Text | Body | `.font(.body)` |
| Table Data | Callout | `.font(.callout)` |
| Trend Indicator | Caption 2, Bold | `.font(.caption2).bold()` |

### Color Palette for Analytics

**Use Apple's semantic colors for automatic dark mode support:**

| Purpose | SwiftUI Color | Notes |
|---------|--------------|-------|
| Primary text | `.primary` | Black/white auto-switches |
| Secondary text | `.secondary` | Gray, auto-switches |
| Background | `Color(.systemBackground)` | White/dark auto |
| Grouped BG | `Color(.systemGroupedBackground)` | For card backgrounds |
| Accent/Brand | `.accentColor` | Set in Asset Catalog |
| Positive trend | `.green` | Revenue up, growth |
| Negative trend | `.red` | Revenue down, decline |
| Neutral/info | `.blue` | Informational metrics |
| Warning | `.orange` | Alerts, thresholds |

**Custom Brand Colors (Asset Catalog):**
Create these in `Assets.xcassets` for WileyAnalytics branding:
- `WileyPrimary` - Main brand color
- `WileySecondary` - Accent color
- `WileyChartPalette1-5` - Consistent chart data series colors

---

## Icons & Imagery

### SF Symbols Categories for Analytics Apps

Download the **SF Symbols app** to browse and export: [developer.apple.com/sf-symbols](https://developer.apple.com/sf-symbols/)

**Dashboard Icons:**
| Icon | SF Symbol Name | Use |
|------|---------------|-----|
| Dashboard | `square.grid.2x2` | Main dashboard tab |
| Reports | `doc.text.magnifyingglass` | Reports section |
| Analytics | `chart.xyaxis.line` | Analytics tab |
| Settings | `gearshape` | Settings tab |
| Profile | `person.circle` | User account |
| Notifications | `bell` | Alerts |
| Filter | `line.3.horizontal.decrease` | Data filters |
| Export | `square.and.arrow.up` | Export data |
| Refresh | `arrow.clockwise` | Refresh data |
| Calendar | `calendar` | Date picker |
| Compare | `arrow.left.arrow.right` | Period comparison |

### App Icon Design

- **Guidelines:** [developer.apple.com/design/human-interface-guidelines/app-icons](https://developer.apple.com/design/human-interface-guidelines/app-icons)
- **Template:** Available in the Apple Design Resources Figma/Sketch kit
- **Tips for Analytics App Icon:**
  - Use a simple chart/graph motif
  - Keep it recognizable at small sizes (29pt)
  - Use your brand colors
  - Avoid text in the icon

---

## Layout Patterns for Analytics Apps

### Responsive Layouts

Use SwiftUI's adaptive layout system:

```swift
// Adaptive grid that works on iPhone and iPad
LazyVGrid(columns: [
    GridItem(.adaptive(minimum: 160))
], spacing: 16) {
    KPICard(title: "Revenue", value: "$12.4K", trend: .up(12))
    KPICard(title: "Users", value: "1,234", trend: .up(8))
    KPICard(title: "Sessions", value: "5,678", trend: .down(3))
    KPICard(title: "Conversion", value: "3.2%", trend: .neutral)
}
```

### Navigation Architecture

**Recommended for WileyAnalytics:**

```
TabView
├── Dashboard (NavigationStack)
│   ├── KPI Overview
│   └── Drill-down Detail
├── Reports (NavigationStack)
│   ├── Report List
│   └── Report Detail
├── Analytics (NavigationStack)
│   ├── Chart Explorer
│   └── Custom Analysis
└── Settings (NavigationStack)
    ├── Account
    ├── Data Sources
    └── Notifications
```

**iPad/Mac: Use NavigationSplitView**
```swift
NavigationSplitView {
    // Sidebar: Categories
} detail: {
    // Main content: Charts, KPIs
}
```

---

## Prototyping Tools

### Free Options
| Tool | Best For | URL |
|------|----------|-----|
| **Figma** (free tier) | UI mockups, component design | [figma.com](https://www.figma.com) |
| **Apple Design Resources** | Starting templates for Figma/Sketch | [developer.apple.com/design/resources](https://developer.apple.com/design/resources/) |
| **Xcode Previews** | Live SwiftUI prototyping in code | Built into Xcode |
| **Swift Playgrounds** | Quick UI experiments | App Store |

### Design-to-Code Workflow
1. **Sketch layouts** in Figma using Apple Design Resources kit
2. **Choose SF Symbols** using the SF Symbols app
3. **Define colors** in Xcode Asset Catalog
4. **Build in SwiftUI** with live previews
5. **Test on device** for touch targets and readability

---

## Sample Apps to Study

These are already in this repository and directly relevant to WileyAnalytics:

### 1. Food Truck App (Dashboard + Charts)
- **Location:** `02-sample-code/apple-sample-code/ui-components/sample-food-truck/`
- **Why:** Shows dashboard layout, Swift Charts integration, multiplatform navigation
- **Steal:** KPI card design, chart configurations, sidebar layout

### 2. Swift Charts Examples (All Chart Types)
- **Location:** `02-sample-code/apple-sample-code/ui-components/VisualizingYourAppsData/`
- **Why:** Every chart type with customization examples
- **Steal:** Chart templates, axis formatting, interactive selection

### 3. Navigation Cookbook (App Structure)
- **Location:** `02-sample-code/apple-sample-code/ui-components/BringingRobustNavigationStructureToYourSwiftUIApp/`
- **Why:** Proper navigation architecture for multi-screen apps
- **Steal:** NavigationStack setup, deep linking, state restoration

---

## Accessibility

Critical for a professional analytics app:

### Key Requirements
- **Dynamic Type:** All text must scale with user's preferred size
- **VoiceOver:** Charts need `accessibilityLabel` descriptions
- **Color Contrast:** 4.5:1 ratio minimum for text
- **Reduce Motion:** Respect `accessibilityReduceMotion` for chart animations
- **Bold Text:** Support `accessibilityBoldText` preference

### Resources
- [Accessibility - HIG](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [Making Your App Accessible (WWDC)](https://developer.apple.com/videos/play/wwdc2023/10034/)
- [Accessibility Inspector](https://developer.apple.com/documentation/accessibility/accessibility-inspector) - Built into Xcode

---

## Recommended Learning Path

For building the WileyAnalytics UI:

### Phase 1: Foundation
1. Read [HIG - Charts section](https://developer.apple.com/design/human-interface-guidelines/charts)
2. Download [SF Symbols app](https://developer.apple.com/sf-symbols/) and browse analytics icons
3. Study the **Food Truck** sample app in this repo

### Phase 2: Build Core UI
4. Set up `TabView` + `NavigationStack` architecture
5. Build KPI cards using `GroupBox` or custom views
6. Integrate Swift Charts for primary data visualization
7. Use `LazyVGrid` for responsive dashboard layout

### Phase 3: Polish
8. Add semantic colors and custom brand palette
9. Implement dark mode (use semantic colors from start)
10. Add accessibility labels to all charts
11. Test on multiple device sizes (iPhone SE through iPad Pro)

### Phase 4: Advanced
12. Add interactive chart selection
13. Implement data export (PDF reports, CSV)
14. Add widget support with WidgetKit charts
15. Build iPad sidebar navigation with `NavigationSplitView`

---

## Quick Links Summary

| Resource | URL |
|----------|-----|
| Human Interface Guidelines | [developer.apple.com/design/human-interface-guidelines](https://developer.apple.com/design/human-interface-guidelines/) |
| Apple Design Resources (Figma/Sketch) | [developer.apple.com/design/resources](https://developer.apple.com/design/resources/) |
| SF Symbols | [developer.apple.com/sf-symbols](https://developer.apple.com/sf-symbols/) |
| Swift Charts Docs | [developer.apple.com/documentation/charts](https://developer.apple.com/documentation/charts) |
| SwiftUI Docs | [developer.apple.com/documentation/swiftui](https://developer.apple.com/documentation/swiftui/) |
| Color Guidelines | [developer.apple.com/design/human-interface-guidelines/color](https://developer.apple.com/design/human-interface-guidelines/color) |
| App Icon Guidelines | [developer.apple.com/design/human-interface-guidelines/app-icons](https://developer.apple.com/design/human-interface-guidelines/app-icons) |
| Accessibility | [developer.apple.com/accessibility](https://developer.apple.com/accessibility/) |

---

**Last Updated:** March 22, 2026
