# Downloaded Apple Sample Code Projects

This directory contains curated Apple sample code projects cloned from official repositories.

## 📦 Available Projects

### UI Components & SwiftUI (54 MB)

#### 1. **Food Truck** (WWDC22 Sample)
- **Location:** `ui-components/sample-food-truck/`
- **Source:** [github.com/apple/sample-food-truck](https://github.com/apple/sample-food-truck)
- **Description:** Comprehensive SwiftUI multiplatform app from WWDC22
- **Features:**
  - NavigationSplitView
  - Swift Charts integration
  - WeatherService API
  - Order tracking system
- **Platforms:** iOS, iPadOS, macOS
- **Open in Xcode:** `Food Truck.xcodeproj`

#### 2. **Visualizing Your App's Data (Swift Charts)**
- **Location:** `ui-components/VisualizingYourAppsData/`
- **Source:** [github.com/apple-sample-code/VisualizingYourAppsData](https://github.com/apple-sample-code/VisualizingYourAppsData)
- **Description:** Building complex and interactive charts using Swift Charts
- **Features:**
  - Bar charts, line charts, area charts
  - Interactive chart components
  - Data visualization best practices
- **Open in Xcode:** `SwiftChartsExample.xcodeproj`

#### 3. **Bringing Robust Navigation Structure to Your SwiftUI App**
- **Location:** `ui-components/BringingRobustNavigationStructureToYourSwiftUIApp/`
- **Source:** [github.com/apple-sample-code/BringingRobustNavigationStructureToYourSwiftUIApp](https://github.com/apple-sample-code/BringingRobustNavigationStructureToYourSwiftUIApp)
- **Description:** Implementing navigation links, stacks, destinations, and paths
- **Features:**
  - NavigationStack
  - NavigationPath
  - Deep linking
  - State restoration
- **Open in Xcode:** `NavigationCookbook/NavigationCookbook.xcodeproj`

#### 4. **Using SwiftUI With UIKit**
- **Location:** `ui-components/UsingSwiftUIWithUIKit/`
- **Source:** [github.com/apple-sample-code/UsingSwiftUIWithUIKit](https://github.com/apple-sample-code/UsingSwiftUIWithUIKit)
- **Description:** Incorporating SwiftUI views into UIKit applications
- **Features:**
  - UIHostingController
  - SwiftUI in UIKit view hierarchy
  - Bridging UIKit and SwiftUI
- **Open in Xcode:** `UseSwiftUIWithUIKit.xcodeproj`

---

### Networking (1 MB)

#### 5. **SwiftNIO Examples**
- **Location:** `networking/swift-nio-examples/`
- **Source:** [github.com/apple/swift-nio-examples](https://github.com/apple/swift-nio-examples)
- **Description:** Collection of SwiftNIO example applications
- **Examples Include:**
  - HTTP/2 client and server
  - TLS/SSL examples
  - JSON-RPC implementation
  - SMTP client
  - Connect proxy
  - Backpressure file I/O
- **Format:** Swift Package Manager projects
- **Open:** Individual `Package.swift` files in each example

---

### ARKit / RealityKit (820 KB)

#### 6. **ARKitScenes Dataset**
- **Location:** `arkit-realitykit/ARKitScenes/`
- **Source:** [github.com/apple/ARKitScenes](https://github.com/apple/ARKitScenes)
- **Description:** 3D indoor scene understanding dataset with training code
- **Features:**
  - Real-world RGB-D data
  - 3D scene understanding
  - Visualization scripts
  - Training code examples
- **Note:** Research-focused dataset, not a traditional sample app

---

## 🚀 Quick Start

### Open a SwiftUI Sample
```bash
cd ui-components/sample-food-truck
open "Food Truck.xcodeproj"
```

### Explore Networking Examples
```bash
cd networking/swift-nio-examples
ls -d */  # List all examples
cd http2-server
swift build
swift run
```

### View All Xcode Projects
```bash
find . -name "*.xcodeproj"
```

---

## 📊 Summary

- **Total Projects:** 6 curated samples
- **Total Size:** ~56 MB
- **Coverage:**
  - ✅ SwiftUI fundamentals
  - ✅ Swift Charts
  - ✅ Navigation patterns
  - ✅ UIKit integration
  - ✅ Networking (SwiftNIO)
  - ✅ ARKit/3D scenes

---

## 🔗 Additional Resources

For more sample code, visit:
- [Apple Sample Code Library](https://developer.apple.com/documentation/samplecode)
- [apple-sample-code GitHub](https://github.com/apple-sample-code)
- [Apple GitHub Organization](https://github.com/apple)

---

**Downloaded:** February 26, 2026
