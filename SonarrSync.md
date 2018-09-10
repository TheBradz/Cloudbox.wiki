# Intro

## Goal

It is designed to keep two running instances shows in sync.

## Why

Primary use is for users who are looking to have their own UHD category. Currently Sonarr both are unable to support two copies of a show, to achieve having two qualities of the same show users must set up another Sonarr role. This requires the user to add their desired media to both instances. Combined with services like Traktarr this can take some time. 

## How

This script looks for shows that are in Sonarr but are not found in Sonarr4k. Shows that meet this are added through the web API.

# Setup

## Install

For ease of installation it is recommended to have run both `sudo ansible-playbook cloudbox.yml --tags sonnar` and sudo ansible-playbook cloudbox.yml --tags sonnar4k` before running this role for the first time.

Sonarr:
`sudo ansible-playbook cloudbox.yml --tags sonnar_sync`

## Configure

Navigate to `cd /opt/sonarr_sync/`

And make your changed to the `Config.txt` file.

### API Keys

**Note:** If you have already set up Sonarr and Sonarr4k your api keys will be provided. If not you can fill it in or remove `Config.txt` and run the install again.

### Paths

If you rolled with the basic paths when setting up Sonarr you can leave `rootFolders = ` and `current_path = ` alone.

Set the desired path for Sonarr4k in `new_path = /Movies4k/`

### Profile IDs

Profile IDs are numbered how they appear in your settings. If you made no changes to the defaults in Sonarr and Sonarr4k the defaults will work for you.

If you made changes you must change them in the config, `profileId = #` is the 4k versions while `profileIdMatch = #` is the master server's id. 

## Run

### Working

To run SonnarSync use the command:
`python3 SonarrSync.py`

### Testing

If you would like to test it without making any changes use:
`python3 RadarrSync.py --debug --whatif`