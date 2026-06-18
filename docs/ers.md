## **1. Project Description**
**Web Addiction Blocker** is a sophisticated digital wellness application designed to combat internet addiction through "Pre-commitment" and "Physical Friction" strategies. Unlike standard blockers, Web Addiction Blocker operates via a high-performance **Local DNS VPN protocol** to intercept and filter web traffic directly on the device.

The core philosophy of the project is to bridge the gap between a user's long-term goals (productivity/health) and their short-term impulses (social media scrolling). By requiring a **physical QR code** located away from the user’s immediate environment to unlock restricted sites, the app introduces a "cooling-off" period that breaks the cycle of impulsive digital consumption.

### **How it works:**
*   **The Engine:** A local `VpnService` acts as a DNS proxy, redirecting addictive domains to a null IP (0.0.0.0).
*   **The Barrier:** Once a block is active, it remains impenetrable unless a Master QR code is scanned.
*   **The Intent:** Users set strict schedules, turning their phones into tools for focus rather than sources of distraction.

---

## **2. Design Language: Material Design 3 (Material You)**
The application will adhere strictly to **Material Design 3 (M3)** guidelines to ensure a modern, accessible, and integrated experience on Android 7.0 to 14+.

### **A. Visual Philosophy**
*   **Dynamic Color:** Integration with the Android "Material You" engine, allowing the app’s color scheme to harmonize with the user's wallpaper.
*   **Psychological Tones:** The interface should use calming, neutral tones (blues, greens, and soft greys) to reduce user anxiety. High-contrast colors should only be used for active blocking states or warnings.
*   **Clarity over Complexity:** A clean, spacious layout to help users feel in control of their digital environment.

### **B. Key UI Components**
*   **Navigation:** A **Bottom Navigation Bar** for primary top-level destinations (Home, Domains, Statistics, Settings).
*   **Cards:** Elevated and outlined cards to group domain information, timers, and scheduled intervals.
*   **Floating Action Button (FAB):** A single, prominent FAB in the "Domains" tab to quickly add new restrictions or templates.
*   **Top App Bar:** Center-aligned titles with consistent "Status" indicators showing whether the VPN protection is active.
*   **Typography:** Utilization of the **Roboto** or **Google Sans** typeface for high readability.

### **C. User Interface (UI) Modules**
1.  **Dashboard (Home):** A focal point showing the "Current Focus State," active timers, and a quick "Scan to Unlock" entry point.
2.  **Domain Manager:** A list-based view with swipe-to-edit capabilities for managing blacklisted URLs and their specific schedules.
3.  **Analytics Hub:** Visual charts and counters showing "Cravings Blocked" and "Time Saved" using Material 3 data visualization styles.
4.  **QR Setup Wizard:** A step-by-step immersive flow for pairing the Master Key or generating a printable PDF.

---

## **3. Localization & Language Policy**
**Web Addiction Blocker is an English and Spanish application.**

*   **User Interface:** All labels, buttons, descriptions, and instructions will be written in English or Spanish, depending on the device's configuration.
*   **System Messages:** Error handling, notifications, and "Always-on VPN" prompts will be displayed in English or Spanish.
*   **Onboarding:** The setup process and "Addiction Education" tips provided within the app will utilize clear, professional English or Spanish to ensure global accessibility for English and Spanish-speaking users.
*   **Codebase:** All variable names, comments, and documentation within the Kotlin source code will follow English-exclusive naming conventions.

---

## **4. Technical Stack Summary**
*   **Language:** Kotlin (100%).
*   **Architecture:** MVVM (Model-View-ViewModel) with Clean Architecture principles.
*   **UI Framework:** Jetpack Compose (for Material 3 implementation).
*   **Networking:** `VpnService` API (Local DNS Proxy).
*   **Local Database:** Room Persistence Library.
*   **Background Tasks:** WorkManager for persistent re-blocking logic.
*   **Vision:** Google ML Kit for high-speed QR scanning.

---

## Functional Requirements

### **FR01: DNS Interception Engine (Core VPN Service)**
**Description:**  
The application must implement a local VPN tunnel using Android's `VpnService` API to intercept outgoing network traffic. This engine will specifically target and capture UDP packets directed to port 53 (the standard DNS port) to analyze domain name resolution requests without requiring root access.

**Acceptance Criteria:**
*   The application establishes a stable TUN interface upon activation.
*   All DNS queries from the device are successfully routed through the local `VpnService`.
*   The engine identifies and isolates DNS packets from other types of network traffic.
*   The system operates locally; no user data or traffic is sent to external proxy servers.

---

### **FR02: Selective Resolution and Domain Filtering**
**Description:**  
The system must analyze the intercepted DNS packets and compare the requested domain against the active blacklist. If a match is found, the engine will "spoof" the response by returning a non-routable IP address (e.g., `0.0.0.0` or `127.0.0.1`). If the domain is not blocked, the request is forwarded to the real DNS server.

**Acceptance Criteria:**
*   Blocked domains must resolve to `0.0.0.0`, resulting in a "Site not found" or "Connection refused" error in the browser/app.
*   Allowed domains must resolve correctly to their legitimate IP addresses.
*   The filtering process adds a latency of less than 100ms to the resolution request.
*   The system supports exact matches and sub-domain filtering (e.g., blocking `facebook.com` also blocks `m.facebook.com`).

---

### **FR03: Blacklist Management Interface**
**Description:**  
The application must provide a user-friendly interface to manage a database of restricted URLs. This includes the ability to add new domains, edit existing ones, or remove them. The list must be stored persistently in a local database (such as Room or SQLite).

**Acceptance Criteria:**
*   User can manually input domain names (e.g., `twitter.com`).
*   The system validates the URL format before saving it to the database.
*   The list is persistent across app restarts and device reboots.
*   User can toggle the blocking status of individual URLs without deleting them.

---

### **FR04: Upstream Custom DNS Configuration**
**Description:**  
To ensure compatibility across different network environments (Wi-Fi, 4G/5G) and ISPs, the application must allow the user to manually configure the "Upstream DNS" (the real server used to resolve allowed sites, such as Google DNS `8.8.8.8` or Cloudflare `1.1.1.1`).

**Acceptance Criteria:**
*   The settings menu provides fields to enter Primary and Secondary DNS IP addresses.
*   The system validates that the input is a valid IPv4 or IPv6 address.
*   A "Default" button is provided to reset to a standard secure DNS (e.g., Cloudflare).
*   The VPN engine immediately applies the new DNS settings without needing a device reboot.

---

### **FR05: Per-URL Hourly Scheduling**
**Description:**  
Each URL in the blacklist must have its own independent schedule. The user can define specific time windows (start time and end time) and specific days of the week when the blocking should be active. Outside of these windows, the URL will be accessible even if it is on the list.

**Acceptance Criteria:**
*   User can set multiple time intervals per URL (e.g., Block Instagram from 09:00 to 12:00 and from 14:00 to 18:00).
*   User can select specific days of the week (e.g., Monday to Friday only).
*   The filtering engine checks the current system time against the URL schedule in real-time for every request.
*   The UI clearly displays the "Next Blocking Session" for each URL.

---

### **FR06: Pre-configured Platform Templates**
**Description:**  
To simplify the user experience and ensure effective blocking, the application must provide a library of "Platform Templates." Since modern services often use multiple domains for content delivery (e.g., YouTube uses `googlevideos.com` for the actual video stream), the app will offer pre-grouped sets of domains.

**Acceptance Criteria:**
*   The UI includes a "Templates" section with popular addictive platforms (e.g., YouTube, X/Twitter, Instagram, TikTok, Netflix).
*   Selecting a template automatically adds all associated technical domains to the blacklist (e.g., YouTube template includes `youtube.com`, `googlevideo.com`, `ytimg.com`, and `youtu.be`).
*   The user can preview the list of domains included in a template before adding them.
*   Once a template is added, each domain within it can still be individually managed or scheduled.
*   The system includes a search/filter function to quickly find specific platforms within the template library.

---

### **FR07: Auto-start on Device Boot**
**Description:**  
The application must automatically launch its filtering service as soon as the device finishes its booting process. This ensures that the protection is active before the user has a chance to open addictive apps or websites after turning on the phone.

**Acceptance Criteria:**
*   The app uses a `BroadcastReceiver` to listen for the `ACTION_BOOT_COMPLETED` intent.
*   The `VpnService` starts successfully in the background without requiring the user to manually open the app.
*   The system handles "Direct Boot" mode (Android 7.0+) to ensure the service can start even if the device is encrypted and hasn't been unlocked for the first time.
*   A notification is shown immediately to inform the user that the "Guardian Service" is active.

---

### **FR08: Anti-Termination & Sticky Persistence**
**Description:**  
The application must be highly resilient against being closed by the Android system due to low memory or battery optimization. If the service is killed, the system must attempt to restart it immediately.

**Acceptance Criteria:**
*   The service is implemented as a `Foreground Service` with a "Sticky" start command (`START_STICKY`).
*   The app provides a UI guide to help the user disable "Battery Optimization" for the app in system settings.
*   If the user manually "Force Stops" the app (if permitted), the service should attempt to recover via a secondary watchdog or restart upon the next connectivity change.

---

### **FR09: Master QR Key Configuration**
**Description:**  
The user must be able to "pair" a physical object or a specific code as their unique "Unlock Key." This is done by scanning an existing QR code (e.g., from a book, a printed sheet, or an appliance) that the user commits to keeping in a separate location.

**Acceptance Criteria:**
*   The app provides a "Setup Master Key" interface using the camera.
*   The system hashes and stores the content of the scanned QR code securely in the app's local storage.
*   Once a Master Key is configured, it cannot be changed without performing a "Hard Reset" of the app's data (which acts as a deterrent).
*   The UI confirms that the key has been successfully paired and is ready for use.

---

### **FR10: QR Unlock Interface (Scanner)**
**Description:**  
To temporarily disable a block or access the app settings during a restricted period, the user must scan the previously configured Master QR code. This adds "physical friction" to the act of accessing addictive content.

**Acceptance Criteria:**
*   A dedicated "Unlock" button opens a fast, offline QR scanner (using ML Kit for Android in its Bundled version, not Google Code Scanner).
*   The scanner must validate the scanned code against the stored Master Key hash in less than 2 seconds.
*   Upon a successful match, the app activates the "Temporary Access" timer (defined in FR05).
*   Failed attempts are logged, and a "Cool-down" period is applied after 3 failed scans to prevent brute-forcing.

---

### **FR11: QR Code Generation & Printing Support**
**Description:**  
If the user doesn't have a physical QR code to use as a key, the application must be able to generate a unique, high-entropy QR code. The user can then save this code as an image or PDF to print it out.

**Acceptance Criteria:**
*   The app includes a QR generator using the ZXing library.
*   The generated code contains a unique, random string to ensure it cannot be easily guessed.
*   An "Export/Print" button allows the user to save the QR code to the device's gallery or share it as a PDF.
*   The app displays a warning advising the user to print the code and delete the digital copy from their phone to maintain the effectiveness of the addiction control.

---

### **FR12: Temporary Access Timer Logic**
**Description:**  
Upon a successful QR scan, the application must transition from a "Strict Block" state to a "Temporary Access" state. This state must be governed by a countdown timer that automatically restores the block once the time expires, requiring no further user intervention to re-arm the protection.

**Acceptance Criteria:**
*   The user can define the "Grace Period" duration (e.g., 5, 10, or 15 minutes) before scanning.
*   The UI displays a prominent, real-time countdown timer while the access is active.
*   The transition back to "Strict Block" must occur even if the app is in the background or the screen is off.
*   The system uses `WorkManager` to ensure the re-blocking task is executed even if the device restarts during the countdown.

---

### **FR13: Daily Unlock & Attempt Counter (Statistics)**
**Description:**  
The application must track and display two specific metrics for each URL: the number of times the URL was successfully unlocked via QR and the number of times the DNS engine blocked an attempt to access it. This provides the user with visibility into their "cravings" and "relapses."

**Acceptance Criteria:**
*   The database stores a timestamped log for every blocked request and every successful QR scan.
*   The UI shows a "Daily Dashboard" with the total count per URL for the current 24-hour period.
*   Stats are reset automatically at midnight, but a historical summary (e.g., "Last 7 days") remains available.
*   Data is stored locally and never uploaded to any cloud service.

---

### **FR14: Progressive Relapse Deterrent (Cooldown)**
**Description:**  
To prevent the user from "chain-scanning" the QR code to stay on a site all day, the system must implement a progressive cooldown. Each subsequent unlock within the same day becomes more difficult or requires a waiting period.

**Acceptance Criteria:**
*   The system tracks the number of unlocks in the last 24 hours.
*   A "Wait to Scan" timer can be implemented (e.g., the 1st scan is instant, the 2nd requires waiting 2 minutes before the camera opens, the 3rd requires 5 minutes).
*   The UI clearly communicates why the delay is happening, reinforcing the "Anti-Addiction" purpose.

---

### **FR15: Device Administrator Integration (Anti-Uninstall)**
**Description:**  
To prevent the user from simply uninstalling the app during a moment of high craving, the app will request "Device Administrator" privileges. This makes the uninstallation process significantly more tedious by requiring multiple extra steps in the system settings.

**Acceptance Criteria:**
*   The app includes a "Hard Lockdown" toggle that prompts the user to activate the Device Admin permission.
*   When active, the "Uninstall" button in the system settings is greyed out or triggers a system warning.
*   The app provides clear instructions on how to deactivate this mode, but the deactivation itself can be tied to the QR scan logic (adding more friction).

---

### **FR16: VPN Integrity & Settings Watchdog**
**Description:**  
The app must monitor the status of the Android VPN settings. If the user manually turns off the VPN from the system notification or settings, the app should detect this change and immediately prompt the user to re-enable it.

**Acceptance Criteria:**
*   The app listens for connectivity and VPN state change broadcasts.
*   If the VPN is disconnected and the app is not in "Temporary Access" mode, it sends high-priority notifications every 60 seconds until the VPN is restored.
*   The app provides a "Repair Connection" button that uses an `Intent` to take the user directly to the system's "Always-on VPN" settings.
