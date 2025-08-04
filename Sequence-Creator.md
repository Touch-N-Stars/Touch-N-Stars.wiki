# Sequence Creator Plugin

### 🎯 **Aim of the Plugin**  
The Sequence Creator Plugin provides a modern, visual interface for creating professional astrophotography sequences directly within Touch'N'Stars. This plugin allows users to design complex imaging workflows that are fully compatible with N.I.N.A, making sequence creation more accessible and intuitive.

### 🧩 **Important Notes**  
- This plugin **requires Touch'N'Stars to be connected to N.I.N.A**.  
- Sequences created with this plugin are fully compatible with **N.I.N.A's Advanced Sequencer**.
- The plugin generates standard N.I.N.A JSON sequence files that can be loaded directly into N.I.N.A.
- **Version compatibility**: Works with all N.I.N.A versions that support the Advanced Sequencer.

---

## 🔧 **Accessing the Plugin**

The Sequence Creator Plugin is enabled by default in Touch'N'Stars. To access it:

1. Open Touch'N'Stars in your browser or mobile app
2. Navigate to the **Plugins** section
3. Select **Sequence Creator** from the available plugins
4. The modern sequence editor interface will open

---

## 📋 **Plugin Overview**

The Sequence Creator organizes your imaging workflow into **three main containers**:

### 1. **Start Sequence** 
Actions executed at the beginning of your imaging session:
- Equipment preparation
- System initialization
- Safety checks

### 2. **Target Sequence**
Main imaging sequence for your astronomical target:
- Target navigation
- Focusing routines
- Guiding setup
- Image capture

### 3. **End Sequence**
Actions executed at the end of your session:
- Equipment shutdown
- Safety procedures
- Data management

---

## ⚙️ **Available Actions**

### Start Actions

#### **Unpark Telescope**
- Unparks the telescope mount for imaging operations
- **Usage**: Essential for automated sessions when telescope starts parked

#### **Cool Camera**
- Cools the camera to a specified target temperature
- **Settings**:
  - **Target Temperature**: Set in degrees Celsius (e.g., -10°C)
  - **Duration**: Cooling time in minutes
- **Usage**: Critical for reducing thermal noise in long exposures

---

### Target Actions

#### **Target Settings**
- Defines the astronomical target for your sequence
- **Settings**:
  - **Target Name**: Name of your target object
  - **RA/Dec Coordinates**: Right Ascension and Declination
  - **Position Angle**: Camera rotation angle in degrees
- **Usage**: Must be configured before other target actions

#### **Slew to Target**
- Navigates the telescope to your target
- **Options**:
  - **Slew Only**: Simple goto without centering
  - **Slew and Center**: Goto with platesolving for precision
  - **Slew/Center/Rotate**: Full positioning with camera rotation
- **Usage**: Essential for accurate target positioning

#### **Run Autofocus**
- Performs automatic focusing routine
- **Settings**: Uses current autofocus settings from N.I.N.A
- **Usage**: Ensures sharp images throughout the session

#### **Start Guiding**
- Initiates autoguiding system
- **Settings**:
  - **Force Calibration**: Option to force new calibration
- **Usage**: Critical for long exposures to prevent star trailing

#### **Smart Exposure**
The core imaging action with comprehensive settings:


**Basic Settings**:
- **Exposure Time**: Duration in seconds (e.g., 180s)
- **Gain**: Camera gain setting
- **Offset**: Camera offset value
- **Binning**: Pixel binning (1x1, 2x2, etc.)

**Advanced Settings**:
- **Filter**: Select from available filter wheel filters
- **Image Type**: LIGHT, DARK, FLAT, BIAS, SNAPSHOT
- **Image Count**: Number of exposures to capture
- **Dither Frequency**: Dither every N exposures (0 = no dithering)

**Special Features**:
- **Meridian Flip Support**: Automatically handles meridian flips
- **Filter Integration**: Works seamlessly with connected filter wheels

---

### End Actions

#### **Stop Guiding**
- Stops the autoguiding system
- **Usage**: Clean shutdown of guiding at session end

#### **Warm Camera**
- Warms up the camera after imaging
- **Settings**:
  - **Duration**: Warm-up time in minutes
- **Usage**: Prevents condensation when powering down

#### **Park Telescope**
- Parks the telescope mount in safe position
- **Usage**: Essential for equipment safety

---

## 🎨 **Using the Interface**

### Action Management

#### **Adding Actions**
1. Click the **"+ Add Action"** button in any container
2. Select the desired action from the **Action Library**
3. The action appears in the container with default settings
4. Configure the action parameters as needed

#### **Configuring Actions**
- **Parameter Fields**: Click on any setting to modify values
- **Validation**: Real-time validation shows parameter status
- **Tooltips**: Hover over fields for helpful information
- **Enable/Disable**: Toggle actions on/off with the power button

#### **Organizing Actions**
- **Drag & Drop**: Reorder actions by dragging action cards
- **Move Buttons**: Use up/down arrows to reposition actions
- **Duplicate**: Copy actions with the duplicate button
- **Delete**: Remove actions with the trash button

### Advanced Features

#### **Undo/Redo System**
- **50-step history**: Full undo/redo capability
- **Keyboard Shortcuts**: Ctrl+Z (undo), Ctrl+Y (redo)
- **Visual Feedback**: Actions are highlighted when modified

#### **Template Management**
- **Load Template**: Start with pre-configured basic sequences
- **Save as Default**: Save your current sequence as default template
- **Clear All**: Reset entire sequence to start fresh

---

## 📤 **Export Options**


The Sequence Creator provides multiple export options:

### **Download JSON**
- Exports sequence as N.I.N.A compatible JSON file
- **Usage**: Save sequences for later use or sharing
- **Format**: Standard N.I.N.A Advanced Sequencer format

### **Copy to Clipboard**
- Copies sequence JSON to system clipboard
- **Usage**: Quick transfer to other applications
- **Format**: Formatted JSON ready for pasting

### **Send to N.I.N.A**
- **Direct Integration**: Sends sequence directly to connected N.I.N.A instance
- **Auto-Load**: Sequence appears immediately in N.I.N.A's Advanced Sequencer
- **Status Feedback**: Confirmation when transfer succeeds

---

## 🔍 **Target Integration**


### **Target Search**
- **Object Database**: Search thousands of astronomical objects
- **Coordinate Entry**: Manual RA/Dec input
- **Favorites**: Save frequently used targets
- **Sky Chart**: Visual target selection

### **Smart Defaults**
- **Current Time**: Calculates optimal imaging times
- **Location Awareness**: Uses your observatory coordinates
- **Altitude Tracking**: Shows target visibility

---

## ✅ **Validation System**

The plugin includes comprehensive validation to ensure sequence quality:

### **Real-time Validation**
- **Parameter Checking**: Validates all action parameters
- **Dependency Verification**: Ensures action order makes sense
- **Equipment Compatibility**: Checks against connected devices

### **Visual Status Indicators**
- **Green Checkmarks**: Valid, ready actions
- **Yellow Warnings**: Actions need attention
- **Red Errors**: Critical issues requiring fixes
- **Gray Icons**: Disabled actions

### **Common Validation Messages**
- **"Target must be set before slewing"**: Configure Target Settings first
- **"Invalid exposure time"**: Check exposure time values
- **"Filter not available"**: Selected filter not in wheel
- **"Coordinates out of range"**: Check RA/Dec values

---

## 🚀 **Example Workflows**

### **Basic DSO Imaging Sequence**

**Start Container:**
1. **Unpark Telescope**
2. **Cool Camera** (Target: -10°C, Duration: 10 min)

**Target Container:**
1. **Target Settings** (M31, RA: 00h 42m 44s, Dec: +41° 16′ 09″)
2. **Slew to Target** (Slew and Center)
3. **Run Autofocus**
4. **Start Guiding** (Force Calibration: Yes)
5. **Smart Exposure** (180s, Gain: 100, Count: 50, Dither: 5)

**End Container:**
1. **Stop Guiding**
2. **Warm Camera** (Duration: 10 min)
3. **Park Telescope**

### **Multi-Filter RGB Sequence**

**Target Container:**
1. **Target Settings** (Target object)
2. **Slew to Target** (Slew/Center/Rotate)
3. **Run Autofocus**
4. **Start Guiding**
5. **Smart Exposure** (Red filter, 180s, Count: 20)
6. **Smart Exposure** (Green filter, 180s, Count: 20)
7. **Smart Exposure** (Blue filter, 180s, Count: 20)

---

## 🔧 **Troubleshooting**

### **Common Issues**

#### **Plugin Not Loading**
- Ensure Touch'N'Stars is connected to N.I.N.A
- Check that plugins are enabled in settings
- Refresh the browser/app

#### **Export Fails**
- Verify all actions are properly configured
- Check that sequence passes validation
- Ensure N.I.N.A connection is active

#### **Actions Not Available**
- Confirm required equipment is connected
- Check N.I.N.A plugin compatibility
- Verify equipment profiles in N.I.N.A

#### **Validation Errors**
- Review each action's parameter settings
- Ensure logical action order (Target Settings before Slew)
- Check coordinate formats and ranges

### **Performance Tips**

- **Large Sequences**: Keep sequences under 100 actions for optimal performance
- **Complex Parameters**: Use validation to catch errors early
- **Regular Saves**: Export sequences regularly to avoid data loss
- **Template Usage**: Create templates for repeated workflows

---

## 📱 **Mobile Optimization**

The Sequence Creator is fully optimized for mobile devices:

### **Touch Interface**
- **Tap to Edit**: Touch action cards to modify parameters
- **Swipe Gestures**: Swipe to reveal action options
- **Pinch to Zoom**: Zoom interface elements as needed
- **Responsive Design**: Adapts to all screen sizes

### **Mobile-Specific Features**
- **Large Touch Targets**: Optimized for finger navigation
- **Simplified Menus**: Streamlined interface for small screens
- **Auto-Save**: Preserves work during app switching
- **Offline Editing**: Continue working without connection

---

## 🎓 **Best Practices**

### **Sequence Design**
1. **Start Simple**: Begin with basic sequences, add complexity gradually
2. **Test First**: Always test sequences with short exposures initially
3. **Validate Often**: Check validation status before exporting
4. **Use Templates**: Create reusable templates for common workflows

### **Action Organization**
1. **Logical Order**: Arrange actions in execution order
2. **Equipment First**: Handle equipment setup before imaging
3. **Safety Last**: Include safety actions in End container
4. **Group Related**: Keep related actions together

### **Parameter Settings**
1. **Conservative Values**: Start with safe parameter values
2. **Document Settings**: Use clear action names and descriptions
3. **Equipment Limits**: Respect equipment capabilities
4. **Weather Awareness**: Consider local conditions

---

The Sequence Creator Plugin transforms complex sequence creation into an intuitive, visual process, making advanced astrophotography workflows accessible to users of all experience levels while maintaining full N.I.N.A compatibility.