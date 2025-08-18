# Webcam Plugin

### 🎯 **Aim of the Plugin**  
The Webcam Plugin provides real-time visual monitoring capabilities for your astrophotography setup directly within Touch'N'Stars. This plugin allows you to stream and display images from any IP camera or webcam to monitor your equipment, weather conditions, or sky conditions during imaging sessions.

### 🧩 **Important Notes**  
- This plugin works with **any IP camera or webcam that provides a snapshot URL**.  
- Supports common camera protocols including **ONVIF, Axis, and generic IP cameras**.
- The plugin provides **smooth image transitions** and configurable refresh rates.
- **Local storage**: All settings are saved locally and persist between sessions.

---

## 🔧 **Accessing the Plugin**

The Webcam Plugin is available in Touch'N'Stars but disabled by default. To access it:

1. Open Touch'N'Stars in your browser or mobile app
2. Navigate to the **Plugins** section
3. Enable the **Webcam** plugin if not already enabled
4. Select **Webcam** from the available plugins
5. The webcam interface will open

---

## 📋 **Plugin Overview**

The Webcam Plugin provides a clean, intuitive interface for monitoring your setup:

### **Main Display**
- **Live Image View**: Real-time display of your webcam feed
- **Smooth Transitions**: Seamless image updates without flickering
- **Loading Indicators**: Visual feedback during image loading
- **Error Handling**: Clear status messages when connection issues occur

### **Control Panel**
- **Auto Refresh Toggle**: Start/stop automatic image refreshing
- **Settings Button**: Access configuration options
- **Status Indicators**: Connection and loading status

---

## ⚙️ **Configuration Settings**

### **Camera Connection**

#### **Snapshot URL**
- Configure the direct URL to your camera's snapshot endpoint
- **Format**: Complete HTTP/HTTPS URL including protocol
- **Usage**: Essential for connecting to your camera

**Common Camera URL Examples:**
- **IP Camera**: `http://192.168.1.100/snapshot.jpg`
- **ONVIF Camera**: `http://192.168.1.100/onvif-http/snapshot?Profile_1`
- **Axis Camera**: `http://192.168.1.100/axis-cgi/jpg/image.cgi`

#### **Refresh Interval**
- Set how frequently images are updated
- **Range**: 0.5 to 10 seconds
- **Default**: 1 second
- **Usage**: Balance between real-time monitoring and network/system load

---

### **Display Options**

#### **Auto Refresh**
- Enables automatic periodic image updates
- **Default**: Disabled for manual control
- **Usage**: Enable for continuous monitoring during imaging sessions

---

## 🎨 **Using the Interface**

### **Starting Camera Monitoring**

1. **Configure Camera URL**:
   - Click the **Settings** button (gear icon)
   - Enter your camera's snapshot URL in the **Snapshot URL** field
   - Click **Close** to save settings

2. **Start Monitoring**:
   - Click the **Play** button to enable auto refresh
   - Images will begin updating at the configured interval
   - The button changes to **Stop** when active

3. **Manual Refresh**:
   - With auto refresh disabled, images update only when settings change
   - Enable auto refresh for continuous monitoring

### **Managing Settings**

#### **Settings Modal**
- **Snapshot URL**: Camera endpoint configuration
- **Refresh Interval**: Slider control from 0.5s to 10s
- **Auto Refresh**: Checkbox to enable/disable automatic updates
- **Connection Status**: Real-time status display
- **Reset Button**: Clear all settings and return to defaults

#### **Status Indicators**
- **Green Status**: Successfully connected and receiving images
- **Red Status**: Connection error or invalid URL
- **Gray Status**: Not configured or disabled
- **Loading Indicator**: Blue pulse when fetching new images

---

## 🔧 **Camera Setup**

### **IP Camera Configuration**

Most IP cameras require basic configuration for snapshot access:

#### **Common Setup Steps**
1. **Find Camera IP**: Use network scanner or camera software
2. **Access Camera Web Interface**: Open camera IP in browser
3. **Enable Snapshot Service**: Look for HTTP/CGI settings
4. **Note Snapshot URL**: Usually found in camera documentation
5. **Test URL**: Verify snapshot URL works in browser

#### **Authentication**
For cameras requiring authentication:
- **Basic Auth**: `http://username:password@192.168.1.100/snapshot.jpg`
- **Token Auth**: Include tokens in URL parameters as required

### **Network Considerations**

#### **Local Network**
- **Direct IP**: Use camera's local IP address
- **Port Configuration**: Include custom ports if needed (e.g., `:8080`)
- **Firewall**: Ensure Touch'N'Stars can access camera

#### **Remote Access**
- **Port Forwarding**: Configure router for external access
- **DDNS**: Use dynamic DNS for changing external IPs
- **VPN**: Recommended for secure remote monitoring

---

## 📱 **Mobile Optimization**

The Webcam Plugin is fully optimized for mobile devices:

### **Touch Interface**
- **Tap Controls**: Easy access to play/stop and settings
- **Touch-Friendly Buttons**: Large, easily tappable interface elements
- **Responsive Design**: Adapts to all screen sizes and orientations

### **Mobile-Specific Features**
- **Auto-Scale Images**: Images automatically fit screen size
- **Gesture Support**: Standard touch gestures for navigation
- **Battery Awareness**: Efficient refresh handling for mobile devices
- **Network Optimization**: Handles mobile network variations gracefully

---

## ✅ **Connection Status**

The plugin provides comprehensive status monitoring:

### **Status Indicators**

#### **Connected (Green)**
- Successfully receiving images from camera
- Display shows **"Connected"** status
- **Last Update** timestamp shown
- Auto refresh working normally

#### **Disconnected (Red)**
- Failed to connect to camera or load images
- **Error message** displayed with details
- Common errors: Invalid URL, network timeout, camera offline

#### **Not Configured (Gray)**
- No snapshot URL configured
- Plugin ready for configuration
- Instructions displayed for setup

### **Error Messages**
- **"No snapshot URL configured"**: Enter camera URL in settings
- **"Failed to load webcam image"**: Check URL and camera accessibility
- **Network timeout errors**: Verify camera is online and accessible

---

## 🔧 **Troubleshooting**

### **Common Issues**

#### **No Image Displayed**
- Verify snapshot URL is correct and accessible
- Test URL directly in web browser
- Check camera is powered on and connected to network
- Verify network connectivity between Touch'N'Stars and camera

#### **Images Not Updating**
- Ensure auto refresh is enabled
- Check refresh interval setting
- Verify camera is still responding
- Look for error messages in status display

#### **Slow Performance**
- Increase refresh interval to reduce load
- Check network bandwidth and latency
- Verify camera response time
- Consider reducing image quality settings

#### **Connection Errors**
- **"Network timeout"**: Camera response too slow or offline
- **"404 Not Found"**: Incorrect snapshot URL path
- **"403 Forbidden"**: Authentication required or access denied
- **"Connection refused"**: Camera service not running or wrong port

### **Performance Tips**

- **Optimal Refresh Rate**: Start with 2-3 seconds, adjust based on needs
- **Network Load**: Consider other devices sharing network bandwidth
- **Camera Limitations**: Some cameras have maximum concurrent connections
- **Browser Performance**: Close unused tabs if experiencing slowness

### **Security Considerations**

- **Local Network Only**: Keep cameras on local network when possible
- **Strong Passwords**: Use secure authentication for camera access
- **Regular Updates**: Keep camera firmware updated
- **Access Control**: Limit camera access to trusted devices only

---

The Webcam Plugin enhances your astrophotography workflow by providing essential visual monitoring capabilities, helping you maintain awareness of equipment status, weather conditions, and overall setup security throughout your imaging sessions.