> SMAMDB is not for standardizing plugin/extension distribution, but rather providing an abstraction of it. As such it does **not** host any files, but only provides information for SMAM (the client) how to download and install an addon.

> SMAMDB may not be the only source for such information. But it is the one that SMAM points to by default. Because of this, as a mean of precaution, only certain users are allowed to directly add plugins/extensions to the database, however:

Anyone can submit a request to have their plugin/extension added here **TODO**.

# Selecting Base URL
**Base URL** is the URL that is automatically searched by SMAM for the specified files (unless the filename itself is a link).

## Files are on AlliedModders
Use the forum post URL only, it's smaller than the whole thread (though a thread works too). To get the post URL only, go to the OP post and look for the "#1" in the very top right corner. You can strip the URL of unnecessary parameters.

*Example*: Thriller

## Files are on GitHub
You should use direct links to the specified files in the repository (as described later). What you can't directly link is your own attachments in the latest release section.

For own attachments in latest release section use just the repository URL.

*Example*: TF2Attributes

## Files are somewhere else
If URL is not recognized SMAM will attempt to construct the download link by simply appending the file name.

*Example*: Updater

## Files are somewhere else and URL cannot be constructed
In such case Base URL is not used and doesn't matter, make sure every filename is a link to where the file is downloaded (as described later). This also means that if the file link updates, the one in the database will need to be updated manually, which is not the goal of using SMAM.

# Inputting Files
A **File** is a combination of path and filename that effectively tell SMAM where to download and place a specific file constituting an addon. **Filename** may be treated in a different way depending on **Base URL**, it can for example refer to a post attachment, GitHub release file or be a whole valid URL on its own. Notes about **Files**:
* Each input on a newline.
* Separate path and filename by semicolon (`;`).
* Format: `(path)/;(file)` (for SM root: `./;(file)`).
* Path is relative to `(mod)/addons/sourcemod/`.
* May go up two directories at most (`../../` == `(mod)/`).
* Archives are extracted preserving their inner directory structure.
* Do not include directories.