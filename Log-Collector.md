# Log Collector Plugin

### 🎯 **Aim of the Plugin**  
The Log Collector Plugin provides an easy way to collect and submit Touch'N'Stars log files to the development team for troubleshooting and support purposes. This plugin automatically packages system logs, debug information, and console outputs into a compressed file for efficient transmission.

### 🧩 **Important Notes**  
- This plugin is **disabled by default** for privacy reasons and must be manually enabled.  
- **Privacy-aware**: Only collects technical logs, no personal data or credentials.
- Generates unique tracking tokens for each submission to help developers identify your specific case.
- **Submission history**: Keeps track of previous submissions with tokens for reference.

---

## 🔧 **Accessing the Plugin**

The Log Collector Plugin must be manually enabled before use:

1. Open Touch'N'Stars in your browser or mobile app
2. Navigate to the **Plugins** section in the settings.
3. **Enable** the **Log Collector** plugin if not already enabled
4. Select **Log Collector** from the available plugins
5. The log collection interface will open

---

## 📋 **Plugin Overview**

The Log Collector Plugin provides a streamlined interface for diagnostic data submission:

### **Main Features**
- **Automatic Log Collection**: Gathers system logs, debug logs, and console outputs
- **Smart Packaging**: Compresses logs into ZIP format for efficient upload
- **Token Generation**: Creates unique tracking tokens for each submission
- **Submission History**: Maintains a record of previous submissions
- **Privacy Protection**: Only collects technical diagnostic information

### **Data Collection**
- **System Logs**: General Touch'N'Stars application logs (last 1000 entries)
- **Debug Logs**: Console debug information and error messages (last 1000 entries)
- **Timestamps**: All log entries include precise timestamps
- **No Personal Data**: Credentials, API keys, and personal information are excluded

---

## 🎨 **Using the Plugin**

### **Submitting Logs**

#### **Basic Submission**
1. **Open Log Collector**: Navigate to the plugin from the Plugins menu
2. **Add Description** (Optional): Enter details about the issue you're experiencing
3. **Click "Collect & Upload"**: The plugin will automatically:
   - Collect recent system and debug logs
   - Generate a unique tracking token
   - Package logs into a compressed ZIP file
   - Upload to the Touch'N'Stars support system

#### **Description Guidelines**
- **Be Specific**: Describe the exact issue or behavior you're experiencing
- **Include Steps**: What were you doing when the problem occurred?
- **Mention Timing**: When did the issue start happening?
- **Hardware Info**: Include relevant equipment details if applicable

**Example Descriptions:**
- "Mount connection lost during 30-second exposures with ASI533MC"
- "Framing fails after meridian flip with EQ6-R Pro"
- "Sequence Creator crashes when adding more than 10 targets"

### **Tracking Submissions**

#### **Generated Tokens**
Each submission generates a unique token in the format: `log_[timestamp]_[random]`
- **Purpose**: Helps developers locate your specific submission
- **Usage**: Include this token when contacting support
- **Storage**: Automatically copied to clipboard and saved in submission history

#### **Submission History**
The plugin maintains a local history showing:
- **Date & Time**: When each submission was made
- **Filename**: The generated ZIP file name
- **Token**: Unique identifier for tracking
- **Actions**: Copy token or remove from history

---

## 📱 **Mobile Support**

The Log Collector Plugin works on all platforms:

### **Mobile Features**
- **Touch Interface**: Large, easily tappable buttons
- **Responsive Design**: Adapts to phone and tablet screens
- **Offline Preparation**: Logs are collected locally before upload
- **Network Awareness**: Handles mobile connection variations

### **Mobile Considerations**
- **Data Usage**: ZIP files are typically 100KB-1MB in size
- **Battery Impact**: Minimal resource usage during collection
- **Storage**: Temporary files are cleaned up after upload

---

## 🔒 **Privacy & Security**

### **Data Collection Policy**
- **Technical Data Only**: System logs, error messages, debug information
- **No Personal Information**: User credentials, API keys, or personal data excluded
- **No Content**: Image files, sequence data, or personal projects not included
- **Anonymized**: No personally identifiable information transmitted

### **Security Measures**
- **Secure Upload**: All data transmitted via HTTPS
- **Token-Based Access**: Unique tokens prevent unauthorized access to submissions
- **Local Storage**: Submission history stored only on your device
- **Automatic Cleanup**: Old submissions automatically removed to prevent storage bloat

---

## 📊 **Submission Management**

### **History Management**
- **View History**: See all previous submissions with dates and tokens
- **Copy Tokens**: Click to copy any submission token to clipboard
- **Remove Entries**: Delete specific submissions from local history
- **Clear All**: Remove all submission history (local only, doesn't affect uploaded logs)

### **Storage Limits**
- **History Limit**: Keeps last 100 submissions to prevent storage bloat
- **Automatic Cleanup**: Older entries automatically removed
- **Local Only**: History stored on your device, not on servers

---

## 🔧 **Troubleshooting**

### **Common Issues**

#### **Upload Failures**
- **Network Connection**: Ensure stable internet connection
- **File Size**: Large log files may take longer to upload
- **Server Issues**: Try again later if upload service is temporarily unavailable

#### **Plugin Not Available**
- **Not Enabled**: Check that the plugin is enabled in settings
- **Version Compatibility**: Ensure Touch'N'Stars is up to date
- **Platform Support**: Plugin available on all supported platforms

#### **Missing Logs**
- **Recent Activity**: Plugin collects recent logs, older entries may not be included
- **Console Capture**: Some debug information requires active console capture
- **Log Rotation**: Very old logs may have been automatically cleaned up

### **Best Practices**

#### **When to Submit Logs**
1. **Immediate Issues**: Submit logs right after experiencing a problem
2. **Reproducible Bugs**: Submit logs after reproducing the issue
3. **Performance Problems**: Submit during or immediately after performance issues
4. **Crash Reports**: Submit logs after any application crashes

#### **Effective Reporting**
1. **Clear Descriptions**: Provide detailed issue descriptions
2. **Include Context**: Mention what you were trying to accomplish
3. **Multiple Attempts**: Submit fresh logs if requested by support
4. **Keep Tokens**: Save submission tokens for support communication

---

## 💡 **Support Integration**

### **Working with Support**
- **Include Token**: Always provide the submission token when contacting support
- **Multiple Submissions**: Feel free to submit multiple log sets if requested
- **Follow-up**: Submit new logs after implementing suggested fixes
- **Context**: Explain what changed between different submissions

### **Response Times**
- **Automatic Processing**: Logs are automatically processed and indexed
- **Support Review**: Development team reviews submissions when they have time for it.
- **Tracking**: Use tokens to reference specific submissions in support communications

---

The Log Collector Plugin streamlines the diagnostic process, making it easy to provide the technical information needed for effective troubleshooting while maintaining your privacy and security.