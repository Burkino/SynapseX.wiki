2.1.0
```
[*] Fixed error spoofing not working with autoattach - no more bans on Strucid!
[!] This is the 2nd part of the 2.0 update that we were working on, and we are happy to announce it is ready to release!
[+] Brand new, state of the art UI!
  [+] Added full tabs support, with unsaved edits notifications, etc.
  [+] New editor (no more monaco) - error detection added, etc.
  [+] Added prompts for closing files/clearing your editor (these can be turned off in options)
  [+] Editor has built in support for many predefined themes.
  [+] Output redirection works with built in console now aswell. Use printconsole to go to the UI.
  [+] Added support for keybinds - Ctrl + S & Ctrl + O work as expected now w/ editor.
[!] Your options will be reset with the new update. Please reconfigure them with the new options menu.
[!] PLEASE REPORT ANY BUGS YOU FIND - we did private beta testing before this, but we want to make sure you guys have the best experience possible. Have fun!
```
```
https://cdn.discordapp.com/attachments/548685445425397786/692039256176328754/ewsntzgg.png 
https://cdn.discordapp.com/attachments/548685445425397786/692039256381718618/w8078thd.png
```
```
A few notes for theme designers/similar:
[*] The new editor is at Editor.html, not Monaco.html.
[*] Theme support will be coming soon.
```
```
Known bugs/features which will be implemented:
[*] Script bar scrollers are broken.
[*] TopMost support (forgot to add that)
[*] Script hub images scale improperly
```
```
[*] You can still use Monaco if you like, the interface between them is almost the same. I'll tell in #themes-discussion how to do this if you want.
```

b2
```
[*] Fixed console scroll issue.
[+] Added support for topmost enable/disable.
[+] Added support for toggling to old UI (as requested)
[!] Scrollbars should be fixed soon, its a design issue I cant easily fix. Enjoy!
```
b3
```
[*] Added auto-refresh to scripts folder.
[!] Exceptions will now be copied to your clipboard - please DM me them when they happen!
```
b4
```
[*] Fixed 'index must not be negative' exception.
[*] SxLib update
```
b5
```
[*] Fixed 'IBrowser' exception.
```
b6
```
[*] Fixed 'HResult' exception
[*] Fixed 'base64' exception
```

no version number, changes to legacy ui
```
[+] The legacy UI is now **fully resizable**! A lot of people have been requesting this for ages, and here it is.
[+] Tab system from new UI has been ported over to the legacy UI.
[+] Both UIs now use Ace, not Monaco.
[*] TopMost now actually works & is an option.
[*] Other various fixes.
[!] If you get any weird errors on updating, delete your bin folder. I updated the CefSharp version in this update too, and it might cause unexpected breakage with an old version installed. Make sure to backup your theme first!
[!] Theme devs: This update likely will break themes upon resizing. If you want to give ideas on how we can improve it with this new update, say in #themes-discussion.
https://i.donaldjtrump.io/qamext1e.mp4
```