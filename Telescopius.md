# Telescopius Plugin

### 🎯 **Aim of the Plugin**  
The Telescopius Plugin integrates your Telescopius observing lists directly into Touch'N'Stars, allowing seamless access to your planned targets and quick navigation to objects. This plugin connects to the Telescopius platform to import your personalized target lists with location-based visibility information.

### 🧩 **Important Notes**  
- This plugin **requires a Telescopius account and API key**.  
- **Offline capability**: Once loaded, target lists are cached and remain accessible without internet connection.
- The plugin uses Touch'N'Stars' proxy system to securely access the Telescopius API.
- **Location awareness**: Uses your observatory coordinates to provide visibility information.

---

## 🔧 **Accessing the Plugin**

The Telescopius Plugin is available in Touch'N'Stars but requires setup. To access it:

1. Open Touch'N'Stars in your browser or mobile app
2. Navigate to the **Plugins** section
3. Select **Telescopius** from the available plugins
4. Complete the API key setup if not already configured

---

## 📋 **Plugin Overview**

The Telescopius Plugin provides seamless integration with your Telescopius account:

### **Target List Management**
- **Import Lists**: Automatically loads all your Telescopius observing lists
- **Smart Caching**: Stores lists locally for offline access
- **Location Integration**: Shows visibility information based on your location
- **Real-time Updates**: Refresh lists to sync with Telescopius changes

### **Target Navigation**
- **Quick Access**: Browse targets with coordinates and details
- **Framing Integration**: Send targets directly to Touch'N'Stars framing assistant
- **Target Details**: View object information, coordinates, and notes

---

## ⚙️ **Initial Setup**

### **Creating a Telescopius Account**

1. **Register at Telescopius**:
   - Visit [telescopius.com/users/register](https://telescopius.com/users/register)
   - Create your free account
   - Verify your email address

2. **Generate API Key**:
   - Go to [telescopius.com/api](https://telescopius.com/api)
   - Create a new API key with these settings:
     - **Name**: Touch'N'Stars Integration
     - **Description**: API access for Touch'N'Stars plugin
     - **Access Type**: Read Only
     - **IP Limit**: No limit (recommended)

3. **Configure in Touch'N'Stars**:
   - Open the Telescopius plugin
   - Click **"Configure API Key"**
   - Enter your API key and test the connection
   - Save the configuration

---

## 🎨 **Using the Plugin**

### **Loading Target Lists**

#### **Automatic Loading**
- Target lists are automatically loaded from cache when the plugin opens
- If no cache exists, the plugin prompts you to load from Telescopius

#### **Manual Refresh**
- Click **"Load from Telescopius"** to refresh from the API
- Updates cache with latest changes from your Telescopius account
- Shows loading indicator during sync process

### **Browsing Targets**

#### **List View**
- All your Telescopius lists are displayed with names and IDs
- Click the expand arrow to show objects in each list
- Lists show creation user and list statistics

#### **Object Details**
Each target displays:
- **Name**: Object designation or common name
- **Coordinates**: Right Ascension and Declination in standard format
- **Size**: Angular size in degrees (if available)
- **Notes**: Personal notes from your Telescopius list

### **Target Actions**

#### **Send to Framing**
- Click any target to open the target modal
- Select **"Go to Framing"** to send coordinates to the framing assistant
- Automatically switches to Mount tab with target coordinates loaded
- Ready for slewing and framing operations

---

## 📱 **Mobile Optimization**

The Telescopius Plugin is fully optimized for mobile use:

### **Touch Interface**
- **Tap to Expand**: Touch list headers to show/hide objects
- **Target Selection**: Tap targets to view details and actions
- **Responsive Design**: Adapts to all screen sizes

### **Mobile Features**
- **Offline Access**: Use cached lists without internet connection
- **Quick Navigation**: Fast access to framing and mount controls
- **Touch-Friendly**: Large buttons and clear visual hierarchy

---

## 📊 **Cache Management**

### **Smart Caching System**
- **Automatic Storage**: Lists are cached after successful API load
- **Offline Access**: Use plugin without internet after initial setup
- **Data Freshness**: Cache timestamp shows when data was last updated
- **Efficient Updates**: Only refreshes when explicitly requested

### **Cache Status**
- **Timestamp Display**: Shows when lists were last updated
- **Connection Status**: Indicates online/offline mode
- **Error Handling**: Maintains cached data during connection issues

---

## 🔧 **Troubleshooting**

### **Common Issues**

#### **Plugin Not Loading**
- Ensure Touch'N'Stars version is 1.1.2.0 or newer
- Check that the plugin is enabled in settings
- Verify network connectivity for initial setup

#### **API Key Issues**
- **Invalid Key**: Verify the API key is copied correctly
- **Access Denied**: Ensure key has "Read Only" permissions
- **Rate Limiting**: Wait a moment if too many requests are made

#### **No Target Lists**
- Verify you have created observing lists on Telescopius
- Check that lists contain objects
- Try refreshing from the API

#### **Connection Errors**
- **Network Issues**: Check internet connection on NINA PC
- **Proxy Problems**: Ensure Touch'N'Stars can access external APIs
- **Cache Fallback**: Plugin will use cached data during connection issues


The Telescopius Plugin bridges the gap between planning and execution, bringing your carefully curated target lists directly into Touch'N'Stars for seamless observing session management.