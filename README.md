# TALA downloads

**TALA (Time and Attendance Log Assistant)** helps COA audit teams prepare the DTR marks, Locator Slips, Manual Entries, Office and Travel Orders, Leave forms, WFH Accomplishment Reports and RATA certifications. This page holds the **offline Windows program**. It keeps all records on your own computer and needs no internet, no Cloudflare and no Google sign-in to work.

TALA is not an official COA or ALEMS system.

## Download

Link to share: **https://github.com/sojijimenez/tala-downloads/releases/latest** (it always opens the latest release).

Go to the **[latest release](https://github.com/sojijimenez/tala-downloads/releases/latest)** and download `TALA-Setup-<version>.exe`. (If the page has no files yet, the first version is not out.)

## Install

1. Double-click `TALA-Setup-<version>.exe`.
2. Windows may show a blue window, **Windows protected your PC**, because the program is not code-signed. Click **More info**, then **Run anyway**.
3. Follow the installer. TALA installs for your user only and needs no administrator rights.
4. Open TALA and start adding your team. No license or sign-in is needed.

## Your records

- Records are kept on your computer in `C:\Users\<you>\AppData\Roaming\TALA`. Nothing is sent anywhere.
- Updating TALA keeps your records. Uninstalling keeps them too, unless you answer **Yes** to "Also delete your TALA records".
- Set a Windows password and a screen lock. Anyone who can use your unlocked computer can open TALA.

## Back up your records

Your records exist only on your computer, so make a backup now and then.

1. Open TALA, click the **Setup** tab, and find the **Backup** card.
2. Optional: type a password twice (at least 6 characters). Keep it safe: it cannot be recovered. Without a password, anyone who gets the backup file can read it.
3. Click **Back up this team now**, choose a folder (Downloads is the default) and click **Save**.
4. Copy the `.tala` file somewhere else too, such as a USB stick or Google Drive.

To restore (for example on a new computer): install TALA, open **Setup**, click **Restore a team from a backup file...**, pick the `.tala` file and type its password if it has one. The team comes back as a **new** team; nothing you already have is overwritten. TALA shows a red bar when a team has no backup yet or the last one is a week old.

## Changing computers

Back up on the old computer, install TALA on the new one and restore. To remove the old copy, uninstall TALA there and answer **Yes** to "Also delete your TALA records".

## Updates

Each time TALA starts, and every 6 hours while it is open, it looks (if there is internet) at a tiny file on this page, `latest.json`, to see if there is a newer version. If there is, TALA says so; download the new setup file and run it over the old one, and your records stay. This check is the only time TALA goes online. Nothing about you, your records or your computer is sent. You can turn it off under **Help**, "Check for updates automatically". With no internet nothing happens and TALA works as before.

If you have TALA 0.5.1 or older, install the new version to stop needing a license.

## Check your download

Each release has `SHA256SUMS.txt`. In PowerShell, in the folder with the setup file, run:

```powershell
Get-FileHash .\TALA-Setup-<version>.exe -Algorithm SHA256
```

The value should match the one in `SHA256SUMS.txt`.
