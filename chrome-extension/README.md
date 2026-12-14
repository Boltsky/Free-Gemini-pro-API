# ⚡ OmniBridge Gemini Auto-Sync Chrome Extension

A dedicated Google Chrome extension that automatically extracts the `__Secure-1PSID` and `__Secure-1PSIDTS` cookies and sends them to the OmniBridge proxy without interruption.

---

## 🎯 Features
* **Session burnout protection:** As soon as Google rotates the cookies in the background, it sends the new cookie to your Render server within a fraction of a second.
* **Periodic auto-sync:** Every 15 minutes it checks that the server connection and cookies are still valid.
* **Modern glass UI (Dark Glassmorphism):** Shows the status of your browser cookies, the server address and the last sync time.
* **Dual support:** Detects and syncs both Gemini and ChatGPT.

---

## 🚀 How to install in Chrome (30 seconds)

1. Open **Google Chrome**.
2. In the address bar, enter:
   ```text
   chrome://extensions
   ```
3. Turn on **Developer mode** in the top-right corner.
4. Click the **Load unpacked** button.
5. Select this folder:
   ```text
   c:\Users\Pouiya\Desktop\OmniBridge\chrome-extension
   ```
6. Done! The extension has been added to your browser and starts working with a green icon in the toolbar.
