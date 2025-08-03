# Touch'N'Stars Wiki

### 🏁 **Aim of the WebApp**  
The application is designed to make it easier to control and adjust already configured profiles - directly via a tablet or smartphone. This makes handling more mobile and convenient, especially when setting up the equipment and starting the recording.  

### 🧩 **Important Notes**  
- This WebApp **requires a fully configured and running installation of NINA**.  
- The **Advanced API** plugin in the latest version is required.  
  - The API port must be set to **1888**.  
  - In addition, **“Use Access-Control-Allow-Origin Header”** must be enabled.  
- **Version 2.2.2.0 or newer** is required for Three Point Polar Alignment.  
- The app is intended as a **supplement to the desktop software** and offers **mobile access** to essential functions.  

- ⚠️ **Important**: When using this app, certain **settings in NINA will be automatically adjusted** to ensure full compatibility and functionality with **TouchNStars**:  
  - **Target coordinates** selected in the app are **transferred directly to the mount** via NINA.  
  - In the **Framing** module, the **Offline Skymap** will be automatically selected for better performance on mobile devices.  
  - These adjustments are required for proper operation and are applied automatically during use.

- ✅ **Recommendation**: To avoid conflicts with other workflows or personal settings, it is highly recommended to **create a separate NINA profile specifically for TouchNStars**. This allows you to isolate the app's adjustments and easily switch between configurations without affecting your primary setup.

  
## 🔧 **Installation**
✅ **Install Plugins:**
1. Go to **Plugins > Available Plugins** in NINA.
2. Search for **Advanced API**.
3. Install the plugin.
4. Search for **Touch'N'Stars**.
5. Install it.
6. Restart NINA.

---

- [Video First steps](https://www.youtube.com/watch?v=0chtlhO_cX4&list=PLAT-Qw0mxhRLn1KzFKGRuu3Pur-gjNS2C) 
---

### 2. Configure the Advanced API Plugin
Open the **Advanced API Plugin** settings in NINA and configure:

| Setting | Value |
|:---|:---|
| API Enabled | **Enabled** |
| Create Thumbnails | **Enabled** |
| Port | `1888` |
| Access-Control-Allow-Origin Header | **Enabled** |


👉 **Note:** Port `1888` is needed for communication between Touch'N'Stars and NINA.

---

### 3. Set Up Touch'N'Stars
### Important: Set the Touch'N'Stars Port
- After installation, you can freely choose the **Touch'N'Stars port**.
- The default is **5000**, but you can change it if necessary.
- Example: Set the port to **5010** if port 5000 is already in use.

| Setting | Value |
|:---|:---|
| Webapp Enabled | **Enabled** |
| Port | `e.g. 5000` |
| Use Access_Conrol Headers | **Disabeld** |
---

### 4. Firewall Settings
- Allow the configured Touch'N'Stars port (e.g., 5000 or 5010) through the Windows Firewall.
- Also allow port `1888` for the Advanced API Plugin.
---

### 5. Auto-Detection Feature ✨

Touch'N'Stars includes an **automatic NINA instance detection** feature that can find and configure your NINA setup automatically:

#### How Auto-Detection Works
- **Network Scanning**: Automatically scans your local network for running NINA instances
- **Smart Discovery**: Uses multiple detection methods including WebRTC and native plugins
- **Automatic Configuration**: Once found, automatically fills in the connection details

#### Using Auto-Detection
1. **In the Mobile App**: During initial setup, you'll see an "Auto-Detection" section
2. **Click "Detect"**: The app will scan your network for NINA instances
3. **Wait for Results**: The scan typically takes 30-60 seconds
4. **Automatic Setup**: If found, connection details are filled automatically

#### Detection Process
- Scans the entire local network range (e.g., 192.168.1.1-254)
- Checks the default Touch'N'Stars port (5000) on each IP
- Verifies NINA installation by checking `/api/version` endpoint
- Extracts application name and version information

**⚠️ Important**: Auto-detection only works if Touch'N'Stars is configured to use the **default port 5000**. If you changed the port to a different value, you must use manual configuration.

#### When Auto-Detection is Available
- ✅ **Mobile Apps** (Android/iOS): Full auto-detection support
- ⚠️ **Web Browser**: Limited detection capabilities due to browser security restrictions

#### If Auto-Detection Fails
- Ensure NINA is running and the Advanced API plugin is enabled
- Check that both devices are on the same network
- Verify firewall settings allow API port and your Touch'N'Stars port 5000
- Use manual configuration as fallback

---

### 6. Access Touch'N'Stars

Open a browser on your device and enter:

```
http://<your-NINA-PC-IP-address>:<port>
```

Examples:
- If your NINA PC IP is **192.168.1.23** and the port is **5000**:  
  👉 `http://192.168.1.23:5000`
- If you changed the port to **5010**:  
  👉 `http://192.168.1.23:5010`
---

### 7. Using the App

- [Video First Steps with app](https://youtube.com/shorts/ESFqo3h-6sk?feature=share)
#### Andriod
<a href="https://play.google.com/store/apps/details?id=com.TouchNStars.dev"><img alt="Jetzt bei Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/de_badge_web_generic.png" height="60"></a>
1. Download the Touch'N'Stars APK from GitHub or from the Play Store.
2. Install it on your Android device (minimum Android 10).
3. At first launch, you can either:
   - **Use Auto-Detection**: Click "Detect" to automatically find your NINA instance
   - **Manual Configuration**: Enter manually:
     - **Instance Name:** any name you like
     - **IP Address:** your NINA PC's IP address
     - **Port:** the port you configured (e.g., 5000 or 5010)
#### iOS
[![Im App Store laden](https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/de-de?size=250x83)](https://apps.apple.com/us/app/touch-n-stars/id6744902856)
1. Download the Touch'N'Stars App from the App Store
2. Install it
3. At first launch, you can either:
   - **Use Auto-Detection**: Click "Detect" to automatically find your NINA instance
   - **Manual Configuration**: Enter manually:
     - **Instance Name:** any name you like
     - **IP Address:** your NINA PC's IP address
     - **Port:** the port you configured (e.g., 5000 or 5010)
---

You can now control your setup **completely from your smartphone or tablet**!
---

### Quick Checklist

| Step | Task |
|:---|:---|
| 1 | Install NINA + Plugins |
| 2 | Configure Advanced API Plugin |
| 3 | Install and configure Touch'N'Stars |
| 4 | Set firewall rules |
| 5 | Use auto-detection or manual setup |
| 6 | Test the connection (Browser or App) |
| 7 | Start imaging! 🚀 |
---

# ➔ **Overview of the functions**
- The most important functions can be accessed via the navigation bar
- The icons in the navigation bar are displayed and shown depending on the status of the connected devices. Devices that cannot be operated during a running sequence are also hidden 

![graphic](https://github.com/user-attachments/assets/587fd180-a88d-4ff3-be0a-80bbdd7ed5e1)

#### Equipment
![image](https://github.com/user-attachments/assets/b9e38f6a-80ae-4cf9-9c86-d73382efcb93)
- As long as no equipment is connected, a NINA profile can be selected. The settings for the camera are also adopted by NINA.
- The equipment can be connected or disconnected using the individual buttons.

![image](https://github.com/user-attachments/assets/459f95c7-5676-42a0-888a-23a0695f8586)

- Green frame means is connected

![image](https://github.com/user-attachments/assets/6e109957-537a-45a1-9083-ac81e96e6744)

- Orange frame means there is a restriction. This can be viewed using the info button

![image](https://github.com/user-attachments/assets/560651b1-ef17-4093-af13-669060d089da)

- Red frame means there is an error

![image](https://github.com/user-attachments/assets/44465657-4ed3-45ea-a8e4-c5b5513f96b0)



#### Camera
![grafik](https://github.com/user-attachments/assets/73e61221-c619-4d33-8452-6c053a5b251a) 

This page is used to operate the camera and take a photo.

Depending on which functions the camera supports, the setting options are displayed.
To do this, the “Info & settings” must be opened

##### - Settings:
  - The exposure time can be set in seconds
  - ISO or gain can be set
  - you can set the binnig here
  - you can set the readout mode here
  - Cooling can be started with the target temperature (in °C) and the duration (in minutes) for cooling down.
When stopped, the camera is warmed up for the set time.
  - The dew heater can be switched on/off
  - If a filter wheel is connected, the filter can be adjusted.
  - If a rotator is connected, the angle can be set in degrees and the rotator can be moved
  - You can set whether a platesolve should be performed after recording

![grafik](https://github.com/user-attachments/assets/317dbdb0-7960-49fa-bfb9-09abe275a043)

##### - Info
  - All relevant camera data is displayed here
##### - Main view
  - Click “Start recording” to create an image with the set values (gain / ISO and exposure time). The current status of the recording is displayed in the button.
  - If “Continuous loop” is activated, an image is created until the check mark is removed.
  - An ongoing exposure can be cancelled with “Cancel”.
  - Once an image is finished, it is displayed. 
##### - Zoom
  - Press on the picture. A window opens in which you can zoom the image

##### - Center here
  - Platesolve must be activated for this function
  - With DLSR, the camera settings must be set in NINA in the Framinig Assistant
  - If the platesolve was successful, this icon is displayed at the top right of the screen. 

![grafik](https://github.com/user-attachments/assets/a901c9ed-b508-4a3b-8021-88996f890b49)
  - If you press it, a new window opens. Here you can move the small frame on the picture.
  - the new destination can be approached using the slew / slwe and center buttons

![grafik](https://github.com/user-attachments/assets/a8f9b3ca-9820-4d0a-b025-2debfd3c2203)

#### Filterwheel
- You can control the filter wheel on the camera page under Settings
- If you want to change the filters manually. Use the filter wheel of the API. This is compatible with Touch N Stars.

![image](https://github.com/user-attachments/assets/ba7a2702-1eb6-4711-a2ed-c4cae2a01a1f)


#### Focuser / Autofocus
![graphic](https://github.com/user-attachments/assets/b59ca21a-04b2-4b6c-91fc-dd478646a0bd)

The focuser can be controlled, and the autofocus started on this page

##### - Manual position
- The focuser can be moved manually using “New position”.
- The available current information is displayed above.

##### Autofocus
- The autofocus can be started using “Start autofocus” and can also be cancelled again when it is running.
- When the autofocus is running. A live curve is displayed
- The last autofocus curve of the current session is displayed under the “Autofocus graphic”. This can also be collapsed.
- If an error occurs, this is displayed instead of the curve

![graphic](https://github.com/user-attachments/assets/0f48eb83-4891-42d2-bffa-a890c3fb2ccf)

#### Mount
![grafik](https://github.com/user-attachments/assets/a1ecc8b2-0009-4c1d-bc75-27d379802e0e)

- The mount is controlled here.
- It can be panned to a target and centered via Platesolve.
- If the plugin “Three Point Polar Alignment” is installed. The polar alignment can be carried out with its help
- The color of the icon changes depending on the operating status
  - Red = Parked
  - Yellow = No tracking active
  - Green = Tracking active

##### - Controlling the mount
- The mount can be moved to “Parked”, “Unparked” and “Home position”.
- Tracking can be started and stopped
- They can also be controlled manually.

![image](https://github.com/user-attachments/assets/441f44fe-c5f2-408f-873e-deeeb1c9823d)

##### - Panning to the target
![image](https://github.com/user-attachments/assets/a450ba4c-5113-4e83-a396-6fa75ae2f3a6)

- An object can be searched for using the search function. 
- There is a list of the brightest stars
- An image of the target object is displayed below it. 
You can select whether it should be loaded from the NINA cache or online.
- A sky chart with the current time is displayed
- The coordinates for RA and DEC or Alt / Az can also be entered or adjusted manually.
- The target is approached with “Slew”
- With “Slew and center” it is approached and centered using Platesolve.
- Rotate is used to rotate the camera, the settings for this come from the framing assistant

##### - Skychart
![image](https://github.com/user-attachments/assets/49b7fb01-04f7-4fed-b770-568a0301c13b)
- It shows the course of the destination.
- The dark area indicates the astronomical twilight and night

##### - Framingassistant
- A destination must be selected for the Assistant to be available

![image](https://github.com/user-attachments/assets/9b80b6ea-0749-4b8b-9355-49fa171e998b)
- The frame can be moved in the target image
- With "field of view" you can adjust the field of view of the target
- "Camera rotation" can be used to rotate the image as it should be later
- You can also use Platesolve to determine the current rotation of the camera and set it up manually

![image](https://github.com/user-attachments/assets/809cabed-7ff1-447c-a01c-ea07e8f5138b)

##### - Set target of the sequence
- This button is used to replace the current destination of the sequence. 
- If there are several destinations in a sequence, only the first one is replaced.

##### - TPPA “Three Point Polar Alignment”
- TPPA can be started and stopped
- The current status is displayed.
- The alignment errors for altitude and azimuth are displayed and the correction direction is shown with arrows or text
- The total error is also displayed.

![image](https://github.com/user-attachments/assets/39bd28ad-f2a6-4d51-98b3-2e9b8baf7e27)

![image](https://github.com/user-attachments/assets/55702070-0ab9-4c43-b530-5b24204a5ecc)  
This symbol can be used to open a window that displays the error with an arrow diagram. 
The display adapts to the error and changes colour.
- Red = error greater than 2" 
- Yellow = error greater than 1" 
- Green = error less than 1"

![image](https://github.com/user-attachments/assets/3e4b9030-77e2-472a-8e91-8d4019b1e131)
This enlarges the view to make it easier to read from greater distances

---
#### Dome
![image](https://github.com/user-attachments/assets/7a130554-0948-4ccd-9520-1e482d0601ff)

- The current information is displayed.
- Depending on what the dome supports, it can be controlled

#### Flatdevice
![image](https://github.com/user-attachments/assets/6bebf8d9-d0a3-4ad2-af30-d449957aaa63)

- The flatdevice can be controlled here
- The color of the icon changes depending on the operating status
  - Red = Closed
  - Yellow = Light on
  - Green = Open

#### Flatassistant
![image](https://github.com/user-attachments/assets/ae2c01a7-dfac-40ee-808f-63f042b474fa)

![image](https://github.com/user-attachments/assets/4d1508e8-474c-4496-ad21-2cf603e9a020)

- You can slew the mount to the zenith
- You can choose between three functions
  - Auto exposure
  - Auto brightness
  - Skyflat
- The functions are the same as in NINA


#### Guider
![image](https://github.com/user-attachments/assets/62a433d5-721a-4734-b4dc-a65460c8ffe9)

- With "Start" the guider can be started without recalibration
- Guiding is started with "Start with calibration". However, a calibration is carried out first.
- Stop, stopt the guiding
- The graph shows the same as in NINA. The settings are adopted from NINA.

![image](https://github.com/user-attachments/assets/6d4eb649-5c53-4449-9b5c-cce89a77267e)

###### Guider Graph
The guider graph displays real-time guiding performance data using a combined chart with multiple data series:

**How to Open:**
- **Button Location**: Bottom status bar (viewfinder/crosshair icon)
- **Toggle**: Click the button to show/hide the graph
- **Visual Feedback**: Button glows green when graph is active
- **Auto-Display**: Graph automatically appears when on the Guiding page

**Data Displayed:**
- **RA Distance (Blue Line)**: Right Ascension correction distance in arcseconds
- **Dec Distance (Red Line)**: Declination correction distance in arcseconds  
- **RA Duration (Blue Bars)**: Duration of RA correction pulses in milliseconds
- **Dec Duration (Red Bars)**: Duration of Dec correction pulses in milliseconds
- **Dither Points (Orange Triangles)**: Shows when dithering operations occurred

**Chart Features:**
- **Dual Y-Axes**: Left axis shows distance in arcseconds, right axis shows pulse duration in milliseconds
- **Real-time Updates**: Chart updates automatically as new guiding data arrives from NINA
- **Dynamic Scaling**: Y-axis automatically adjusts to accommodate the data range
- **History Size**: Shows the last N data points as configured in NINA's guider settings
- **Performance Optimized**: No animation for smooth real-time updates

**How to Read the Graph:**
- **Distance Lines**: Show the guiding accuracy - smaller values indicate better tracking
- **Duration Bars**: Show how long correction pulses were sent to the mount
- **Dither Markers**: Orange triangles appear at the bottom when dithering occurs
- **Trend Analysis**: Consistent small corrections indicate good guiding performance

The graph provides the same information as NINA's desktop guiding graph, allowing you to monitor guiding performance directly from your mobile device.

##### PHD2 Integration

When PHD2 is connected, additional functions become available in the guider section:

###### PHD2 Live Image
- The PHD2 camera image is displayed as background
- A green rectangle shows the locked guide star position
- Guiding lines (cross) appear through the guide star when guiding is active
- The star image button toggles additional overlays on/off

###### Calibration Assistant
The "CAL" button opens the calibration assistant which helps find optimal calibration positions:
- **Dec Offset**: Set declination offset in degrees (-90° to +90°)
- **Meridian Offset**: Distance from meridian (default 15°)
- **East/West**: Choose which side of meridian to use
- **Slew to Position**: Automatically moves mount to calculated position
- **Start Calibration**: Begins PHD2 calibration process
- The assistant calculates positions based on current time and location

###### PHD2 Settings
Access via the settings button (gear icon):
- **Profile Selection**: Choose PHD2 equipment profile and connect/disconnect
- **Force Calibration**: Toggle whether to force calibration on each start
- **Exposure Time**: Adjust PHD2 exposure time
- **RA Algorithm Parameters**:
  - MinMove: Minimum movement threshold
  - MaxMove: Maximum movement allowed
  - Aggression: How aggressively to correct (0-100%)
  - Hysteresis: Prevents oscillation (0-100%)
  - Predictive Weight: Forward prediction (0-100%)
  - Reactive Weight: Response strength (0-100%)
  - Slope Weight: Trend correction factor
  - Exp Factor: Exponential scaling
- **Dec Algorithm Parameters**: Similar controls for declination axis

###### Star Components
When enabled, shows additional information:
- **Guide Star Image**: Enlarged view of the locked star
- **Star Profile**: Graph showing star quality and focus

###### Status Display
The guider status is shown with colored indicators:
- Green: Guiding active
- Blue: Calibrating
- Yellow: Looping (searching for star)
- Red: Lost lock or error
- Gray: Stopped

#### Sequencer
##### Load Sequence from Directory
Touch'N'Stars can now automatically load Advanced Sequences from the standard NINA sequence directory:

- **Automatic Discovery**: Scans the NINA sequence directory for available .json sequence files
- **Dropdown Selection**: Shows all available sequences in a dropdown menu
- **Refresh Function**: Refresh button to scan for newly added sequences
- **One-Click Loading**: Select a sequence from the dropdown to load it automatically
- **Status Feedback**: Visual confirmation when sequences are loaded successfully

###### How to Use:
1. Navigate to the Sequence page
2. Use the "Load sequence from directory" section at the top
3. Select a sequence from the dropdown (if sequences are available)
4. The sequence will be loaded automatically into NINA
5. Use the refresh button to update the list if you add new sequences

**Note**: Only Advanced Sequencer .json files with DSO containers are supported.

##### Sequence Control
![grafik](https://github.com/user-attachments/assets/1f057cc3-2396-4c6a-8c82-1fa3393a1d87)

- If a sequence is loaded, the current status is displayed here.
- The sequence can be started and stopped and, if necessary, the entire sequence can be reset.

![grafik](https://github.com/user-attachments/assets/8d40e4e0-6202-4b79-bc1f-27db96d02ceb)

##### Sequence Editing

Touch'N'Stars includes functionality to edit certain sequence parameters directly from the mobile interface:

###### When Editing is Available
Sequence editing is only possible when all of the following criteria are met:
- A valid Advanced Sequence is loaded
- The sequence contains **no unsupported plugins** (Target Scheduler, or Powerups plugins)
- The sequence **state data is not too complex** (under 4000 keys for performance)
- The sequence is **not currently running**

###### Edit Mode
- **Edit Button**: Pencil icon in the bottom-right corner (when editing is available)
- **Toggle**: Click to enter/exit edit mode
- **Container Restriction**: Most editing is only allowed in the **"Start" container** (index 1)

###### Editable Fields
When edit mode is active, you can modify the following parameters:

**Exposure Settings:**
- **ExposureTime**: Exposure duration in seconds
- **Gain**: Camera gain setting
- **Offset**: Camera offset setting

**Timing Parameters:**
- **Hours/Minutes/Seconds**: Time-based settings for conditions and triggers
- **Duration**: Duration settings for various actions
- **AfterExposures**: Number of exposures before action

**Positioning:**
- **DistanceArcMinutes**: Distance in arc minutes for dithering
- **PositionAngle**: Rotation angle settings
- **Amount**: Movement amount for various actions
- **SampleSize**: Sample size for autofocus

**Equipment Settings:**
- **Temperature**: Target temperature for cooling
- **Brightness**: Flat panel brightness
- **MinutesOffset**: Time offset in minutes
- **Iterations**: Number of iterations/repetitions
- **Mode**: Operating mode settings
- **DeltaT**: Temperature delta settings

###### Enable/Disable Functions
- **Toggle Button**: Power icon next to sequence items, triggers, and conditions
- **Enable/Disable**: Switch items between active and disabled states
- **Status Change**: Visual feedback with color-coded status indicators

###### Read-Only Restrictions
Some items are read-only and cannot be edited:
- **Smart Exposure containers**: Automatically managed exposure sequences
- **Running sequences**: No editing while sequence is active
- **Certain plugin containers**: Some advanced containers are protected

The edit mode provides a convenient way to make quick adjustments to exposure times, gain settings, and timing parameters without needing to return to the desktop NINA interface.

#### Sequence monitoring
- When a sequence is running, the last image and its data are displayed here.
   - If you click on the image, it will open larger.
- A graphic of “HFR” and “Number of stars” of the entire sequence is displayed below it
- The guide graph and the curve of the last autofocus can be displayed
- It is possible to set what is to be displayed

#### Safety Monitor
- When this is connected, a small sign is displayed at the bottom left. This is green if everything is OK and changes to red if something is unsafe

![graphic](https://github.com/user-attachments/assets/5ca1110e-c7d4-4bab-865d-1f22b71dd3cd)


#### Current status / Last log entries
- The last log message from NINA is displayed at the bottom. Therefore it depends on the log setting of NINA. I recommend “Info” here

![grafik](https://github.com/user-attachments/assets/432c37fa-7e36-4901-8000-be562ae9cd1d)

- If you click on “Current message”, the log with the last 100 entries is loaded.
- In both cases, errors are displayed in red, warnings in orange and everything else in green

![grafik](https://github.com/user-attachments/assets/3c9dfd22-c090-48e0-b367-d703348adef7)

#### debug
- you can activate the debug option in the settings
- A new button appears with which the window can be opened.

![image](https://github.com/user-attachments/assets/3cc99361-e6ab-4098-9f88-6f687d612a59)




