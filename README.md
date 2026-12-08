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
4. Open TALA. On first start it asks for your email and shows a **computer code**.

## License

TALA works only with a license for your email and your computer. Send your email and the computer code to the person who shared TALA with you; you will get a license text back. Paste it into the box and click **Activate**. A license lasts 12 months. After it ends you can still open, back up and export your records, but new work dated after the license's last month cannot be saved until you renew.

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

To restore (for example on a new computer): install TALA, activate it with your license, open **Setup**, click **Restore a team from a backup file...**, pick the `.tala` file and type its password if it has one. The team comes back as a **new** team; nothing you already have is overwritten. TALA shows a red bar when a team has no backup yet or the last one is a week old.

## Changing computers

A license belongs to one email on one computer. To move: back up on the old computer, restore on the new one (it needs its own license: send your email and the new computer code), then uninstall TALA on the old computer and answer **Yes** to "Also delete your TALA records". The developer will cancel the old computer's license; it locks itself the next time it is online.

## Updates and license checks

Each time TALA starts, and every 6 hours while it is open, it looks (if there is internet) at a tiny file on this page, `latest.json`. The file says which version is newest, and lists computers whose license was **cancelled** (for example after a person moved to a new computer). If a newer version exists, TALA says so; download the new setup file and run it over the old one, and your records stay. If your computer is on the cancel list, TALA becomes read-only: you can still open, back up and export your records, but new work cannot be saved. With no internet nothing happens and TALA works as before. Nothing about you, your records or your computer is sent. This check cannot be turned off.

## Check your download

Each release has `SHA256SUMS.txt`. In PowerShell, in the folder with the setup file, run:

```powershell
Get-FileHash .\TALA-Setup-<version>.exe -Algorithm SHA256
```

The value should match the one in `SHA256SUMS.txt`.
