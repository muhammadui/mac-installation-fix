# macOS / OS X Installer "Application Is Damaged" & "Can't Be Verified" Error Fix

If you encounter the **"This copy of the Install macOS / OS X application is damaged"** or **"can't be verified"** error while installing older versions of macOS or OS X (such as Mavericks, Yosemite, El Capitan, Sierra, High Sierra, Mojave, or Catalina), the issue is usually caused by an **expired Apple signing certificate** (most older installer certificates expired on **October 24, 2019**).

Setting your Mac's system clock back to a valid date before the certificate expired allows the installation to proceed.

---

## Solution

### 1. Disconnect from the Internet (Crucial)
Turn off **Wi-Fi** (via the top-right menu bar) or unplug your **Ethernet cable** before changing the date. If your Mac stays connected to the internet, it will automatically sync with Apple's time servers and reset the clock back to the current year.

### 2. Open Terminal
In the macOS Recovery screen, click **Utilities** in the top menu bar and select **Terminal**.

### 3. Set the System Date
Run the command that matches your installer's timeline. 

> **Note on Format (`MMDDhhmmYY`):** Older OS X Recovery environments (such as El Capitan) require a **2-digit year (`YY`)** rather than a 4-digit year (`YYYY`). Using the 2-digit format below works across both older and newer Recovery versions.

#### Recommended (Works for most 2016–2019 installers, including El Capitan, Sierra, High Sierra, and Mojave)
Sets the clock to **October 23, 2019, at 12:00 PM** (one day before Apple's mass certificate expiration):
```bash
date 1023120019
```

#### Alternative Dates by Year (2015–2019)
If the 2019 date does not work (for example, if you are using an original, early-release installer with an older certificate cutoff), try the commands below in reverse chronological order:

| Year | Command | Date & Time Set | Best For |
| :--- | :--- | :--- | :--- |
| **2019** | `date 1023120019` | Oct 23, 2019 at 12:00 PM | Most re-issued installers (El Capitan – Mojave) |
| **2018** | `date 0523214318` | May 23, 2018 at 9:43 PM | High Sierra & mid-cycle installers |
| **2017** | `date 0615120017` | Jun 15, 2017 at 12:00 PM | Sierra & 2017 installer builds |
| **2016** | `date 0115120016` | Jan 15, 2016 at 12:00 PM | Installers affected by the Feb 14, 2016 certificate cutoff |
| **2015** | `date 1015120015` | Oct 15, 2015 at 12:00 PM | Original late-2015 El Capitan release builds |

### 4. Quit Terminal and Install
1. Verify that Terminal outputs the updated date.
2. Quit Terminal (`Command + Q` or **Terminal > Quit Terminal**).
3. Dismiss any error popup and restart the macOS / OS X installation.
4. Once the installation finishes and you reach the desktop, reconnect to Wi-Fi so your clock updates automatically.

---

## Contributing

If you have improvements, additional date ranges, or fixes for newer macOS versions, feel free to contribute! Fork the repository, make your changes, and submit a pull request.

## Issues

If you encounter any issues or have suggestions, please [create an issue](https://github.com/muhammadui/mac-installation-fix/issues) in this repository.

## License

This project is licensed under the [MIT License](LICENSE) - see the [LICENSE](LICENSE) file for details.
