> These examples will only exhibit **Base URL** and **Files**, as the rest is self explanatory. For detailed explanation, see [this page](https://github.com/Phil25/SMAMDB/wiki/Submitting-a-plugin-or-extension).

# Table of contents
name | defining case
-|-
[Advanced Infinite Ammo](#advanced-infinite-ammo-) | Standard distribution on AlliedModders forums
[AFK Manager](#afk-manager-) | Each file uses their own download URL

# Advanced Infinite Ammo [^](#table-of-contents)
#### Base URL

`https://forums.alliedmods.net/showpost.php?p=1754217`

#### Files
```
plugins/;AdvancedInfiniteAmmo.smx
```
#### Explanation
_AdvancedInfiniteAmmo.smx_ is found as attachment in the post linked by **Base URL**. It's downloaded and placed in `(mod)/addons/sourcemod/plugins/` directory.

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