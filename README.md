# lorbai

Clock page CLK2612230455C, published 2026-12-23 04:55 UTC.

lorbai is a command line helper for amateur astronomers who log observing sessions at a club dark site. It records the target, the seeing and transparency conditions, the instrument setup, and the sketches or notes made at the eyepiece, then produces a tidy log that a club can publish at the end of a season.

## Purpose

Observing logs are easy to start and hard to keep. A night under dark skies brings a dozen targets, several changes of eyepiece, and a rapid decline into cold fingers and fogged optics. By the time the session ends, the details have blurred. lorbai gives the observer a fast way to note each target as it comes, so the log reflects the night rather than a reconstruction of it.

## Session setup

A session begins with lorbai start. The command asks for the site, the date, the telescope, and the observer's initials. It then records the local sky conditions using a seeing scale from one to five and a transparency scale from one to five. The scales are simple enough to judge by eye, and the club's guide sheet gives examples for each level.

Start times are recorded automatically from the system clock, which is accurate enough for logs. Observers who keep a separate chronometer can enter a correction, and the correction is stored with the session.

## Logging a target

Each target is entered with lorbai note. The command takes a catalog designation, such as a double star or a galaxy, and then asks for the eyepiece, the magnification, and a short description. Descriptions follow a loose structure: what the eye saw, how bright it looked, and any color or shape detail. The tool stores the text exactly as typed.

A target can carry a sketch file path. lorbai does not open the sketch, but it stores the path and checks that the file exists before the session is closed, so broken links do not reach the published log.

## Catalog lookups

lorbai includes a small local table of common objects with their coordinates and magnitudes. The table is read only and was prepared from public reference data. The lookup command prints the entry for a designation, which helps observers who are unsure of a number while standing in the dark.

Users can add their own targets to a personal table. Personal entries are kept apart from the shared table and are never published unless the observer exports them.

## Session summary

At the end of the night, lorbai summary prints every target with its time, magnification, and a one line note. It also reports the total number of targets, the mean seeing for the session, and the number of new objects for the observer, meaning targets without an earlier entry in the personal log.

## Publishing

The publish command writes the session to a plain text report that the club can post on its newsletter or website. Reports include the site, the conditions, and the list of targets. Personal details such as the observer's full name are removed unless the observer asks for them to be included.

## Limits

lorbai does not control the telescope, does not drive a mount, and does not compute coordinates from the sky. It has no idea whether a target is above the horizon at the time of entry. Observers are responsible for their own safety and for keeping their night vision, and the tool is designed to be used with a red light and a closed laptop lid whenever possible.

It also cannot judge a description. A faint smudge described as a spiral may be a correct observation or a wish. The club's review process exists to catch that kind of error, and lorbai makes the review easier by keeping the wording next to the conditions.

## Storage

Sessions are stored as folders named with the date and the site. Each folder holds one text file per session, a sketches subfolder, and a small index. Folders can be copied to a backup drive without any special tools, and the index can be rebuilt from the text files if it is lost.

