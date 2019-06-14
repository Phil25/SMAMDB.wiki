> SMAMDB is not for standardizing plugin/extension distribution, but rather providing an abstraction of it. As such it does **not** host any files, but only provides information for SMAM (the client) how to download and install an addon.

> SMAMDB may not be the only source for such information. But it is the one that SMAM points to by default. Because of this, as a mean of precaution, only certain users are allowed to directly add plugins/extensions to the database, however:

Anyone can submit a request to have their plugin/extension added here **TODO**.

# Table of Contents
* [Required information](#required-information-)
* [Selecting Base URL](#selecting-base-url-)
	* [Files are on AlliedModders](#files-are-on-alliedmodders-)
	* [Files are on GitHub](#files-are-on-github-)
	* [Files are somewhere else](#files-are-somewhere-else-)
	* [Files are somewhere else and URL cannot be constructed](#files-are-somewhere-else-and-url-cannot-be-constructed-)
* [Inputting Files](#inputting-files-)
* [Examples](#examples-)

# Required Information [^](#table-of-contents)
SMAMDB requires the following information about a plugin. Most of it is for browsing purposes:

field | description | required for
-|-|-
ID | unique, case insensitive name of the addon | search & install
Author | Person who's put their sweat and tears into bringing this addon to life | search
Plugin ID | AlliedMods' forum plugin ID; `0` - unknown; `-1` - extension | search
[Base URL](#selecting-base-url-) | URL associated with the addon | install
[Files](#inputting-files-) | Paths and filenames constituting the addon | install

# Selecting Base URL [^](#table-of-contents)
**Base URL** is the URL that is automatically searched by SMAM for the specified files (unless the filename itself is a link). SMAM can search for files through AlliedModders posts and GitHub releases, and uses generic ways to find files on other websites.

## Files are on AlliedModders [^](#table-of-contents)
Use the forum post URL only, it's smaller than the whole thread (though a thread works too). To get the post URL only, go to the OP post and look for the "#1" in the very top right corner. You can strip the URL of unnecessary parameters.

#### Examples
* [Advanced Infinite Ammo](https://github.com/Phil25/SMAMDB/wiki/Example-Submissions#advanced-infinite-ammo-)
* [Funcommands X](https://github.com/Phil25/SMAMDB/wiki/Example-Submissions#funcommands-x-)
* [Thriller](https://github.com/Phil25/SMAMDB/wiki/Example-Submissions#thriller-)

## Files are on GitHub [^](#table-of-contents)
You should use direct links to the specified files in the repository (as described later). What you can't directly link is your own attachments in the latest release section.

For own attachments in latest release section use just the repository URL.

#### Examples
* [TF2Attributes](https://github.com/Phil25/SMAMDB/wiki/Example-Submissions#tf2attributes-)

## Files are somewhere else [^](#table-of-contents)
If URL is not recognized SMAM will attempt to construct the download link by simply appending the file name.

#### Examples
* [Updater](https://github.com/Phil25/SMAMDB/wiki/Example-Submissions#updater-)

## Files are somewhere else and URL cannot be constructed [^](#table-of-contents)
In such case Base URL is not used and doesn't matter, make sure every filename is a link to where the file is downloaded (as described later). This also means that if the file link updates, the one in the database will need to be updated manually, which is not the goal of using SMAM.

#### Examples
* [AFK Manager](https://github.com/Phil25/SMAMDB/wiki/Example-Submissions#afk-manager-)

# Inputting Files [^](#table-of-contents)
A **File** is a combination of path and filename that effectively tell SMAM where to download and place a specific file constituting an addon. **Filename** may be treated in a different way depending on **Base URL**, it can for example refer to a post attachment, GitHub release file or be a whole valid URL on its own. Notes about **Files**:
* Input each on a newline.
* Separate path and filename by semicolon (`;`).
* Format: `(path)/;(file)` (for SM root: `./;(file)`).
* Path is relative to `(mod)/addons/sourcemod/`.
* May go up two directories at most (`../../` == `(mod)/`).
* Archives are extracted preserving their inner directory structure.
* Do not include directories.

# Examples [^](#table-of-contents)
If you're having troubles with anything, you can find examples for pretty much every edge case [here](https://github.com/Phil25/SMAMDB/wiki/Example-Submissions).