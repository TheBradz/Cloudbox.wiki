# Intro

RadarrSync and SonarrSync goal is to sync two web servers together. 

## Why

Primary use is for users who are looking to have their own UHD category. Currently Sonarr and Radarr both are unable to support two copies of a movie/show, to achieve having two qualities of the same show users must set up another role. This requires the user to add their desired media to two instances. Combined with services like Traktarr this can take some time. 

## How

This script looks for movies with a specific quality setting on one server and creates the movies on a second server.

# Setup

Sonarr:
`sudo ansible-playbook cloudbox.yml --tags sonnar_sync`
Radarr:
`sudo ansible-playbook cloudbox.yml --tags radarr_sync`

Navigate to the desired `/opt` folder

Sonarr:
`cd /opt/sonarr_sync/`

Radarr:
`cd /opt/radarr_sync/`

Edit the provided config.
`nano Config.txt`

Note: If you have already set up Radarr/Sonarr and Radarr4k/Sonarr4k your api keys will be provided. If not you can fill it in or remove "Config.txt" and run the install again.

If you rolled with the basic paths when setting up Radarr and Sonarr you can leave `rootFolders = /movies` and `current_path = /movies/` alone.

Set the desired path for Radarr4k/Sonarr4k in `new_path = /Movies4k/` 

Profile ids are numbered how they appear in your settings. If you made no changes to the defaults in Radarr/Sonarr and Radarr4k/Sonarr4k they defaults will work for you. If you made changes you must change them in the config, `profileId = #` is the 4k versions while `profileIdMatch = #` is the master server's id. 