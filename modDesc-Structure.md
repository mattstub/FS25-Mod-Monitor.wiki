# modDesc.xml Structure
Technical reference for understanding Farming Simulator 25 mod descriptor files.

## Overview
Every FS25 mod contains a `modDesc.xml` file that describes the mod's metadata, content, and requirements.

**Purpose:**
- Tells the game what the mod contains
- Provides display information (title, author, version)
- Defines mod type and compatibility
- Lists store items, vehicles, or placeables

**Location:** Root of mod .zip file
```
FS25_MyMod.zip
├── modDesc.xml          ← This file
├── icon.dds
├── models/
├── textures/
└── ...
```

## Basic Structure

### Minimal modDesc.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<modDesc descVersion="98">
    <author>Your Name</author>
    <version>1.0.0.0</version>
    
    <title>
        <en>My Mod Title</en>
    </title>
    
    <description>
        <en><![CDATA[Mod description here]]></en>
    </description>
    
    <iconFilename>icon.dds</iconFilename>
    <multiplayer supported="true"/>
</modDesc>
```

## Root Element

### `<modDesc descVersion="98">`
**Required root element**
**Attribute:** `descVersion="98"`
- This is the **FS25 format version**, not your mod version
- Always `98` for Farming Simulator 25
- Tells the game which XML schema to use
**Important:** `descVersion` ≠ your mod's version number!

## Core Metadata Elements

### `<author>`
**Optional but recommended**
**Purpose:** Mod creator(s) name
**Example:**
```xml
<author>GIANTS Software</author>
<author>Iconik, Canada FS</author>
<author>ModderName (Textures by ArtistName)</author>
```

**Multiple authors:**
```xml
<author>Author1, Author2, Author3</author>
```

**What the monitor does:**
- Displays in Discord notifications
- Shows "Unknown" if missing

### `<version>`
**Optional but strongly recommended**
**Purpose:** Your mod's version number
**Format:** `Major.Minor.Patch.Build`
```xml
<version>1.0.0.0</version>
<version>2.1.3.5</version>
```

**Version numbering:**
- **Major** (1.x.x.x) - Breaking changes, major features
- **Minor** (x.1.x.x) - New features, backward compatible
- **Patch** (x.x.1.x) - Bug fixes
- **Build** (x.x.x.1) - Build number (optional)

**What the monitor does:**
- Displays in Discord notifications
- Detects updates when version changes
- Shows "Unknown" if missing

**Common mistake:**
```xml
<!-- ❌ WRONG - Don't use descVersion as mod version -->
<modDesc descVersion="98">
  <!-- Missing <version> tag -->

<!-- ✅ CORRECT - Always include <version> -->
<modDesc descVersion="98">
  <version>1.0.0.0</version>
```

### `<title>`
**Required**
**Purpose:** Display name shown in-game and menus
**Format:** Multi-language support
```xml
<title>
    <en>English Title</en>
    <de>German Title</de>
    <fr>French Title</fr>
    <es>Spanish Title</es>
    <ru>Russian Title</ru>
    <pl>Polish Title</pl>
    <it>Italian Title</it>
    <br>Portuguese Title</br>
    <cs>Czech Title</cs>
    <ct>Chinese Traditional</ct>
    <cz>Chinese Simplified</cz>
    <jp>Japanese Title</jp>
    <kr>Korean Title</kr>
    <tr>Turkish Title</tr>
    <ro>Romanian Title</ro>
    <hu>Hungarian Title</hu>
    <nl>Dutch Title</nl>
</title>
```

**Minimum (English only):**
```xml
<title>
    <en>My Mod Title</en>
</title>
```

**What the monitor does:**
- Prefers English (`<en>`) if available
- Falls back to first language found
- Shows filename if no title exists

### `<description>`
**Optional**
**Purpose:** Detailed mod description
**Format:** CDATA section for special characters
```xml
<description>
    <en><![CDATA[
        This mod adds amazing features!
        
        Features:
        - Feature 1
        - Feature 2
        
        Credits: Someone
    ]]></en>
</description>
```
**Multi-language:**
```xml
<description>
    <en><![CDATA[English description]]></en>
    <de><![CDATA[German description]]></de>
</description>
```

**What the monitor does:**
- Not displayed in notifications (too long)
- Can be read with `python run.py test-mod` command

### `<iconFilename>`
**Optional**
**Purpose:** Path to mod icon (shown in mod selection)
**Format:**
```xml
<iconFilename>icon.dds</iconFilename>
<iconFilename>store.dds</iconFilename>
<iconFilename>images/icon.png</iconFilename>
```

**File types:** `.dds` (preferred), `.png`, `.jpg`
**What the monitor does:**
- Records filename for debugging
- Not displayed in notifications

### `<multiplayer>`
**Optional**
**Purpose:** Indicates multiplayer support
**Format:**
```xml
<multiplayer supported="true"/>
<multiplayer supported="false"/>
```

**What the monitor does:**
- Records for debugging
- Not displayed in notifications

## Content Elements

### `<storeItems>`
**For mods with purchasable items**
**Purpose:** List store items (vehicles, equipment, placeables)
**Example:**
```xml
<storeItems>
    <storeItem xmlFilename="vehicles/tractor.xml"/>
    <storeItem xmlFilename="vehicles/trailer.xml"/>
    <storeItem xmlFilename="placeables/shed.xml"/>
</storeItems>
```

**What the monitor does:**
- Counts store items
- Can be seen with `python run.py test-mod`

### `<brands>`
**Optional**
**Purpose:** Define manufacturer brands
**Example:**
```xml
<brands>
    <brand name="JOHN_DEERE" title="John Deere" image="brand_jd.dds"/>
    <brand name="CASE_IH" title="Case IH" image="brand_case.dds"/>
</brands>
```

### `<maps>`
**For map mods only**
**Purpose:** Define custom map
**Example:**
```xml
<maps>
    <map id="MyMap" 
         className="MapClass" 
         configFilename="maps/myMap/myMap.xml"
         previewFilename="maps/myMap/preview.dds">
        <title>
            <en>My Custom Map</en>
        </title>
    </map>
</maps>
```

### `<vehicleTypes>` / `<placeableTypes>`
**For adding new categories**

**Example:**
```xml
<vehicleTypes>
    <type name="customCategory" parent="vehicle" filename="$dataS/scripts/vehicles/Vehicle.lua"/>
</vehicleTypes>
```

### `<l10n>`
**Localization strings**
**Purpose:** Text translations for game UI
**Example:**
```xml
<l10n>
    <text name="function_harvester">
        <en>Harvester</en>
        <de>Mähdrescher</de>
    </text>
    <text name="typeDesc_harvester">
        <en>Type: Harvester</en>
        <de>Typ: Mähdrescher</de>
    </text>
</l10n>
```

## Dependencies
### `<dependencies>`
**Optional**
**Purpose:** Require other mods
**Example:**
```xml
<dependencies>
    <dependency>FS25_requiredMod</dependency>
    <dependency>FS25_anotherMod</dependency>
</dependencies>
```

**Note:** Monitor doesn't check dependencies (yet).

## Actions & Input Bindings

### `<actions>`

**Define custom key bindings**

**Example:**
```xml
<actions>
    <action name="TOGGLE_FEATURE" category="VEHICLE" axis="AXIS_X"/>
</actions>

<inputBinding>
    <actionBinding action="TOGGLE_FEATURE">
        <binding device="KB_MOUSE_DEFAULT" input="KEY_lctrl KEY_f"/>
    </actionBinding>
</inputBinding>
```

## Complete Example

### Full Featured modDesc.xml
```xml
<?xml version="1.0" encoding="utf-8" standalone="no"?>
<modDesc descVersion="98">
    <!-- Basic Info -->
    <author>ModAuthor</author>
    <version>1.2.0.0</version>
    
    <!-- Display Info -->
    <title>
        <en>Advanced Farming Pack</en>
        <de>Fortgeschrittenes Landwirtschaftspaket</de>
    </title>
    
    <description>
        <en><![CDATA[
            This pack adds advanced farming equipment including:
            - Modern tractors
            - Efficient harvesters
            - Various implements
            
            Version 1.2.0 includes new trailers and bug fixes.
        ]]></en>
    </description>
    
    <!-- Files -->
    <iconFilename>icon.dds</iconFilename>
    
    <!-- Compatibility -->
    <multiplayer supported="true"/>
    
    <!-- Store Items -->
    <storeItems>
        <storeItem xmlFilename="vehicles/tractor1.xml"/>
        <storeItem xmlFilename="vehicles/tractor2.xml"/>
        <storeItem xmlFilename="vehicles/harvester.xml"/>
        <storeItem xmlFilename="implements/plow.xml"/>
        <storeItem xmlFilename="implements/cultivator.xml"/>
    </storeItems>
    
    <!-- Brands -->
    <brands>
        <brand name="CUSTOM_BRAND" title="Custom Brand" image="brand.dds"/>
    </brands>
    
    <!-- Localization -->
    <l10n>
        <text name="function_modern">
            <en>Modern Equipment</en>
            <de>Moderne Ausrüstung</de>
        </text>
    </l10n>
</modDesc>
```

## Common Mistakes

### ❌ Using descVersion as mod version
```xml
<!-- WRONG -->
<modDesc descVersion="98">
  <!-- No <version> tag -->
</modDesc>
```
**Result:** Monitor shows version as "98"
**Fix:**
```xml
<!-- CORRECT -->
<modDesc descVersion="98">
  <version>1.0.0.0</version>
</modDesc>
```

### ❌ Missing CDATA in description
```xml
<!-- WRONG - Special characters will break XML -->
<description>
    <en>This & that, "features" <included></en>
</description>
```
**Fix:**
```xml
<!-- CORRECT - Use CDATA -->
<description>
    <en><![CDATA[This & that, "features" <included>]]></en>
</description>
```

### ❌ Missing language code
```xml
<!-- WRONG - No language specified -->
<title>My Mod</title>
```

**Fix:**
```xml
<!-- CORRECT - Use language tags -->
<title>
    <en>My Mod</en>
</title>
```

### ❌ Wrong encoding
```xml
<!-- WRONG - Missing encoding declaration -->
<?xml version="1.0"?>
<modDesc descVersion="98">
```

**Fix:**
```xml
<!-- CORRECT - Include encoding -->
<?xml version="1.0" encoding="utf-8"?>
<modDesc descVersion="98">
```

## Testing Your modDesc.xml

### Using the Monitor
```bash
# Test any mod's modDesc.xml
python run.py test-mod /path/to/mod.zip
```

**Output shows:**
- Title (extracted)
- Version (extracted)
- Author (extracted)
- descVersion (for comparison)
- Validation status

**Example:**
```
✅ Title: My Mod Name
✅ Version: 1.0.0.0
✅ Author: ModAuthor

🔍 descVersion (XML schema): 98
   Note: This is the FS25 mod format version, NOT the mod version

VALIDATION CHECKS:
  ✅ Title extracted successfully
  ✅ Version extracted successfully
  ✅ Author extracted successfully
  ✅ Version is different from descVersion (correct)
```

### Manual Validation
**Extract and view:**
```bash
# Extract modDesc.xml from zip
unzip -p FS25_MyMod.zip modDesc.xml

# Or on Windows
7z e FS25_MyMod.zip modDesc.xml -so
```

**Check for errors:**
```bash
# If xmllint is installed
xmllint --noout modDesc.xml

# Will report any XML syntax errors
```

## What the Monitor Uses

**Fields extracted by monitor:**
| Field | XML Path | Used For |
|-------|----------|----------|
| Title | `<title><en>` | Discord notification display name |
| Version | `<version>` | Version tracking and update detection |
| Author | `<author>` | Creator credit in notifications |
| File size | (from .zip) | Size display in notifications |

**Fields NOT used (but recorded):**
- descVersion (logged for debugging)
- Description (too long for notifications)
- Icon filename (not displayed)
- Multiplayer support (not displayed)
- Store items (counted but not displayed)

---

## Best Practices

### ✅ Always Include
**Minimum recommended tags:**
```xml
<author>Your Name</author>
<version>1.0.0.0</version>
<title><en>Mod Title</en></title>
<description><en><![CDATA[Description]]></en></description>
```

### ✅ Version Numbering
**Use semantic versioning:**
- `1.0.0.0` - Initial release
- `1.0.1.0` - Bug fix
- `1.1.0.0` - New features
- `2.0.0.0` - Major changes

**Increment version** when:
- Fixing bugs
- Adding features
- Changing content
- Updating for game patches

### ✅ Multi-language Support
**At minimum, provide English:**
```xml
<title><en>English Title</en></title>
```
**Better: Add German (large FS community):**
```xml
<title>
    <en>English Title</en>
    <de>German Title</de>
</title>
```

## Schema Documentation
**Official FS25 documentation:**
- Check GIANTS Developer Network (GDN)
- ModDesc schema may have additional elements
- Game version may introduce new tags
**This guide covers:**
- Common elements used by most mods
- What the monitor reads/displays
- Best practices for compatibility

## Further Reading

- [Testing Your Setup](Testing-Your-Setup) - Test mod parsing
- [Common Issues](Common-Issues-and-Solutions) - Parsing troubleshooting
- [Understanding Notifications](Understanding-Discord-Notifications) - What gets displayed

**Questions about modDesc.xml structure?** Ask in [GitHub Discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions)
