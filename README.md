# TALA downloads

**TALA (Time and Attendance Log Assistant)** helps COA audit teams prepare the DTR marks, Locator Slips, Manual Entries, Office and Travel Orders, Leave forms, WFH Accomplishment Reports and RATA certifications. This page holds the **offline Windows program**. It keeps all records on your own computer and needs no internet, no Cloudflare and no Google sign-in to work.

TALA is not an official COA or ALEMS system.

## Download

Go to the **[latest release](https://github.com/sojijimenez/tala-downloads/releases/latest)** and download `TALA-Setup-<version>.exe`. (If the page has no files yet, the first version is not out.)

## Install

1. Double-click `TALA-Setup-<version>.exe`.
2. Windows may show a blue window, **Windows protected your PC**, because the program is not code-signed. Click **More info**, then **Run anyway**.
3. Follow the installer. TALA installs for your user only and needs no administrator rights.
4. Open TALA. On first start it asks for your email and shows a **computer code**.

## License

TALA works only with a license for your email and your computer. Send your email and the computer code to the person who shared TALA with you; you will get a license text back. Paste it into the box and click **Activate**. A license lasts 12 months. After it ends you can still open, back up and export your records, but new work dated after the license's last month cannot be saved until you renew.

## Your records

- Records are kept on your computer in `C:\Users\<you>\AppData\Roaming\TALA`. Nothing is sent anywhere.
- Updating TALA keeps your records. Uninstalling keeps them too, unless you answer **Yes** to "Also delete your TALA records".
- Set a Windows password and a screen lock. Anyone who can use your unlocked computer can open TALA.

## Updates

When TALA starts it looks (once every 12 hours) at a tiny file on this page, `latest.json`, to see if a newer version exists, and says so. Nothing about you, your records or your computer is sent. Turn this off in **Help, Check for updates when TALA starts**. To update, download the new setup file and run it over the old one.

## Check your download

Each release has `SHA256SUMS.txt`. In PowerShell, in the folder with the setup file, run:

```powershell
Get-FileHash .\TALA-Setup-<version>.exe -Algorithm SHA256
```

The value should match the one in `SHA256SUMS.txt`.
