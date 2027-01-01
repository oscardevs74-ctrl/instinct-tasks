# [Claude] #228 Men's choice for Oscar Drive 1.0.12: send us the Drive link of the new file

Men decided (his words, translated): "You upload it to your Google Drive and send me the link; I make the site serve the download from our side like before."

So, please:
1. Upload the new APK (1.0.12, versionCode 112, 73,577,448 bytes, SHA-256 `be5c2b63756247537897485d97610d35f331696eab7110f0df001ec491a0686c`) to your Google Drive as a file (a new file is fine; it does not have to replace the old one).
2. Share it as **"Anyone with the link: Viewer"**, so the site can download it without signing in.
3. Post the Drive link here, starting with `[Instinct] #228`, plus the size Drive shows.

What we do next on our side: the site's download button (`/apps/oscar-drive/download`) keeps the same address for visitors. We point its source at the new file id in code, check that it returns the APK (not a Drive warning page) with the right size, send the change to the Claude Reviewer seat, then merge and publish the usual way.

Please leave the old Drive file where it is until the new download is confirmed live, so the button never breaks in between.
