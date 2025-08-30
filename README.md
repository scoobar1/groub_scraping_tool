# WhatsApp Group Scraping Automation (Enhanced with Extension Check)

## 📌 Overview
This project automates **WhatsApp group scraping** using Python and desktop automation (`pyautogui`, `pyperclip`).  
The system is designed to:
- Search WhatsApp groups by keyword.  
- Extract group invite links or relevant URLs.  
- Save results into structured CSV files.  
- Monitor page loading intelligently via **spinner detection**.  
- Handle **extension availability checks** (to ensure scraping extension is active after CAPTCHA challenges).  

⚡ This enhanced version introduces an **Extension Check System** to make sure the scraping browser extension remains open and operational after CAPTCHA interruptions.  

---

## ✨ Features
- **Automated keyword search** with clipboard paste.  
- **Smart loading detection**: waits until spinners stabilize before continuing.  
- **Content extraction** using right-click menu or backup (Ctrl+A, Ctrl+X).  
- **Robust extension handling**:
  - Detects whether the extension is open via pixel color check.  
  - Reopens the extension if it was closed after CAPTCHA.  
- **CAPTCHA integration**:
  - The script includes hooks to work with CAPTCHA solving tools like [Buster CAPTCHA Solver](https://github.com/scoobar1/Captcha-Solver-project-with-Buster).  
- **Results management**:
  - Extracts URLs using regex.  
  - Saves each keyword’s results to a dedicated CSV file.  
  - Provides real-time logs and a final success/failure report.  

---

## 🛠️ Requirements
- **Python 3.8+**  
- Libraries:
  ```bash
  pip install pyautogui pyperclip pandas
  ```
- Ensure your system supports `pyautogui.pixel()` and screen color sampling.  
- Adjust coordinates in the script according to your screen resolution and browser layout.  

---

## ⚙️ Key Components

### 1. Extension Check System
The script uses **pixel color monitoring** to confirm if the scraping extension is open.  

- **Status coordinates:** `self.STATUS_POSITION`  
- **Expected color:** `self.EXTENSION_OPEN_COLOR`  
- If closed, the script automatically reopens the extension using:  
  - **Guide position:** `self.GUIDE_POSITION`  
  - **Extension icon position:** `self.EXTENSION_POSITION`  

✅ This ensures scraping continues smoothly after CAPTCHAs or page reloads.  

---

### 2. Intelligent Spinner Monitoring
Instead of waiting for a fixed time, the system:
- Reads the color of the spinner area every few seconds.  
- Declares the page loaded when the color remains stable for 3 consecutive checks.  
- Prevents infinite waiting with a 10-minute timeout.  

---

### 3. CAPTCHA Handling (Optional)
The script does **not** solve CAPTCHAs itself.  
However, it includes integration notes for [Buster CAPTCHA Solver](https://github.com/scoobar1/Captcha-Solver-project-with-Buster).  

📌 How to use:
1. Install the Buster extension in your browser.  
2. Position its icon at the coordinates set in the script (`self.EXTENSION_POSITION`).  
3. When a CAPTCHA is encountered, Buster will attempt solving it.  
4. The script verifies that the extension reopens successfully afterwards.  

---

## 🚀 How It Works
1. **Initialization**:  
   Loads keywords, sets coordinates, and checks extension status.  

2. **Keyword Loop**:  
   - For each keyword:
     - Verify extension status.  
     - Clear and paste keyword into search input.  
     - Click search and wait until results load.  
     - Extract results using right-click or backup keyboard method.  
     - Display and save results to CSV.  

3. **Reports**:  
   At the end, a summary report is generated with:  
   - Total keywords processed.  
   - Success count.  
   - Failed keywords.  
   - Success rate.  

---

## 📂 Example Output
For the keyword `programming`, the script generates:

```
programming.csv
```

Content:
```csv
urls
https://chat.whatsapp.com/xxxxxx
https://chat.whatsapp.com/yyyyyy
https://chat.whatsapp.com/zzzzzz
```

---

## ⚠️ Notes & Best Practices
- The script uses **pixel-based automation** — coordinate values must match your screen and browser setup.  
- Run on a **dedicated screen resolution** to avoid misclicks.  
- CAPTCHA solving is external — this script only manages extension re-opening after CAPTCHA.  
- Recommended to use with **stable internet and VPN** if needed to prevent rate-limits.  

---

## 📊 Final Thoughts
This system provides a reliable foundation for **WhatsApp group scraping automation** with enhanced resilience against interruptions.  
Its modular design allows easy extension to:  
- Add new CAPTCHA solvers.  
- Support more advanced extraction logic.  
- Integrate with data pipelines or databases.  


---

## 👤 Author
- **Name:** Mahmoud Essam  
- **Alias:** mrdev  
- **GitHub:** (https://github.com/scoobar1)  

