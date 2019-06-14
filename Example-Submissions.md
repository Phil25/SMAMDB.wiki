> These examples will only outline **Base URL** and **Files**, as the rest is self explanatory. For detailed explanation of these two properties, [this page](https://github.com/Phil25/SMAMDB/wiki/Submitting-a-plugin-or-extension).

# Table of contents
name | defining case
-|-
[Advanced Infinite Ammo](#advanced-infinite-ammo-) | Standard distribution on AlliedModders.
[AFK Manager](#afk-manager-) | Each file uses their own download URL.
[Funcommands X](#funcommands-x-) | File name includes a dynamic part, also is an archive.
[TF2Attributes](#tf2attributes-) | Distribution on GitHub and own download URL.
[TF2Items](#tf2items-) | An archive that must be extracted at `(mod)/` level.
[Thriller](#thriller-) | Standard distribution of multiple files on AlliedModders.
[Updater](#updater-) | Distributing file by constructing URL.

# Advanced Infinite Ammo [^](#table-of-contents)
#### Base URL

`https://forums.alliedmods.net/showpost.php?p=1754217`

#### Files
```
plugins/;AdvancedInfiniteAmmo.smx
```
#### Explanation
_AdvancedInfiniteAmmo.smx_ is not an attachment in the post linked by **Base URL**, but _AdvancedInfiniteAmmo.**sp**_ is. Since there is no direct upload of the binary, it is assumed that it can be compiled on the forums (smx attachment takes precedence of sp if they are of same name). The binary is requested to compile, is downloaded and placed in `(mod)/addons/sourcemod/plugins/` directory, as defined by the path part of the file.

# AFK Manager [^](#table-of-contents)
#### Base URL
`https://forums.alliedmods.net/showpost.php?p=708265`

#### Files
```
plugins/;http://afkmanager.dawgclan.net/plugins/afk_manager4.smx
translations/;http://afkmanager.dawgclan.net/translations/afk_manager.phrases.txt
```
#### Explanation
Each file has their own download link already defined, which means **Base URL** will not be used for anything. First file will be downloaded as the name of the last part in its URL, namely _afk_manager.smx_, and placed in `(mod)/addons/sourcemod/plugins/` directory. Same thing will happen for the second file, except placed in `translations/`.

# Funcommands X [^](#table-of-contents)
#### Base URL
`https://forums.alliedmods.net/showpost.php?p=665771`

#### Files
```
./;funcommandsX_.*.zip
```
#### Explanation
At this moment, attachment in the post of **Base URL** is named _funcommandsX_2.5.zip_. As you may have noticed the _2.5_ part is subject to change. `.*` is a regular expression which will match basically anything of any length. This might result in more than 1 result per expected attachment. If multiple results are detected, SMAM will treat them as having varying version number and will filter the one it thinks is highest. So `addon-.*` out of _addon-1.2_, _addon-1.2-5_, **_addon-1.4-2_**, _addon-1.3-99_ will pick the bold one.

**Archives are assumed to have a valid directory structure inside.** _funcommandsX_2.5.zip_ will be downloaded and extracted preserving its structure at `(mod)/addons/sourcemod/`.

# TF2Attributes [^](#table-of-contents)
#### Base URL
`https://github.com/FlaminSarge/tf2attributes/`

#### Files
```
plugins/;tf2attributes.smx
gamedata/;https://raw.githubusercontent.com/FlaminSarge/tf2attributes/master/tf2.attributes.txt
```
#### Explanation
For GitHub distribution you should just define the download URL using githubusercontent (see 2nd file). What you cannot directly define is your custom attachments of the latest release (not specifying the release tag). The first file, _tf2attributes.smx_, is the file attached by the author at `https://github.com/FlaminSarge/tf2attributes/releases/latest`. It's downloaded and placed in the `(mod)/addons/sourcemod/plugins/` directory. The second file is a direct download link, it's downloaded as the last part of the URL, _tf2.attributes.txt_, and placed in the `(mod)/addons/sourcemod/gamedata/` directory.

# TF2Items [^](#table-of-contents)
#### Base URL
`https://builds.limetech.io/?p=tf2items`

#### Files
```
../../;.*
```
#### Explanation
Since SMAM can already recognize the limetech URL, it knows to expect a single archive file (that it knows how to find on its own), so we can use `.*` to match anything. However, that archive contains a directory structure which must be extracted at `(mod)/` level. Since the path part of the file is always relative to `(mod)/addons/sourcemod/`, it needs to go 2 directories up to properly extract the extension: `../../`.

Keep in mind that you can go only 2 directories up. Going further than that (`../../../`, etc) will cause an error during installation.

# Thriller [^](#table-of-contents)
#### Base URL
`https://forums.alliedmods.net/showpost.php?p=1590169`

#### Files
```
plugins/;thriller.smx
gamedata/;thriller.plugin.txt
```
#### Explanation
On the **Base URL** post, there are two attachments, _thriller.sp_ and _thriller.plugin.txt_. First attachment is compiled and downloaded as _thriller.smx_, then placed in `(mod)/addons/sourcemod/plugins/`. The other is normally downloaded and placed in `(mod)/addons/sourcemod/gamedata/`.

# Updater [^](#table-of-contents)
#### Base URL
`https://bitbucket.org/GoD_Tony/updater/downloads/`

#### Files
```
plugins/;updater.smx
```
#### Explanation
Bitbucket isn't recognized by SMAM. However, it has a nice way of distributing files by defining them in **downloads** category of the repo. That way you can simply append the file name to the **Base URL** to get the download link, which is exactly what SMAM does in case of an unrecognized URL. _updater.smx_ is downloaded using `https://bitbucket.org/GoD_Tony/updater/downloads/updater.smx` and placed in `(mod)/addons/sourcemod/plugins/` directory.