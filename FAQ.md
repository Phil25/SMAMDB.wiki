# Table of Contents
* [What is SMAMDB?](#what-is-smamdb-)
* [I've made a plugin/extension, how can I submit it?](#ive-made-a-pluginextension-how-can-i-submit-it-)
* [Is SMAM required to use SMAMDB?](#is-smam-required-to-use-smamdb-)
* [How does SMAMDB provide SMAM with information?](#how-does-smamdb-provide-smam-with-information-)
* [Which means of distributions does SMAM support?](#which-means-of-distributions-does-smam-support-)
* [Which means of distributions does SMAM _NOT_ support?](#which-means-of-distributions-does-smam-not-support-)

***

## What is SMAMDB? [^](table-of-contents)
SourceMod Addon Manager Database is a complimentary webapp for [SourceMod Addon Manager](https://github.com/Phil25/SMAM/). SMAM contacts SMAMDB in order to retrieve information about how to download and install a plugin or extension. SMAMDB itself does not host any files, only text which SMAM parses.

***

## I've made a plugin/extension, how can I submit it? [^](table-of-contents)
You can submit a request it here **TODO**. Please note that your request will have to be reviewed first which might take time.

***

## Must SMAM use SMAMDB? [^](table-of-contents)
SMAMDB is nothing more than the standard database of information for SMAM. Users may point SMAM to any other webserver which responds to its requests in the same way.

***

## How does SMAMDB provide SMAM with information? [^](table-of-contents)
SMAM issues which addons it needs via a GET variable and expects to receive information in JSON format. The process and format itself is outlined here **TODO**.

***

## Which means of distributions does SMAM support? [^](#table-of-contents)
TODO

***

## Which means of distributions does SMAM _NOT_ support? [^](#table-of-contents)
1. Archives are extracted automatically and it is assumed they contain a **_valid_ SourceMod directory structure** inside. SMAM **does not** support archives which stores files belonging in different directories in a flat structure. Neither does it support archives which have a root directory irrelevant to the SourceMod structure (ex. addon name). SMAM doesn't read the structure and its files, it only extracts it.
1. Addons requiring something of a multiple **Base URL** setup (ex. attachments in multiple posts on AlliedModders). Even if the whole thread is provided, SMAM will fetch only attachments from the first (OP) post. It could be negated by submitting multiple addons. This might be automated with the addition of addon dependencies: with a single master addon pulling a bunch of different addons.