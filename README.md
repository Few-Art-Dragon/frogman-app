# Frogman

A Windows program that removes metadata from photos and videos, and can write new metadata in its
place: date, location, camera, author.

- Drop files or folders into the window and see what they reveal. The list marks files that hold a
  place, an author, a serial number or an AI label, and can show only those. Each file has a small
  picture.
- See the city near which a file was shot, and the small pictures stored inside it, which may still show
  what was cut off or covered later.
- Remove everything, remove only some of it (location, date, camera, author, other), or remove
  everything and fill in your own values.
- Change only some values and keep the rest, or shift all dates if the clock of the camera was wrong.
- Pick the date and time in a calendar. The form starts with the current moment; clear the field to
  write no date. Each next file gets a later date (by 1 second, or as you choose), so that the order
  is kept.
- Pick a place on a map, search for it by name, or let a track of a GPS device give every file its own
  place.
- Save the route that an action camera or drone wrote into a video as a GPX track.
- Take the values of another photo or video into the form.
- Start from a camera template (iPhone 11 and later, Samsung Galaxy, Google Pixel, Canon, Sony) or
  save your own.
- Originals are never changed. Results are saved as copies in the folder you choose. A folder is
  saved with its name and subfolders.
- Files that are done are not processed twice, unless you press "Process all again".
- Copies are named as the chosen camera would do it (`IMG_0001.HEIC`, `DSC00001.JPG`,
  `20240501_183000.jpg`), or as you like.
- Every copy is read again after cleaning. If something could not be removed, the program says what.
  The details show the metadata of the original and of the copy, and whether the picture and the sound
  are still the same.
- Paste files or a picture, such as a screenshot, with Ctrl+V. Copy the finished files with Ctrl+C and
  paste them into a messenger or a folder.
- Select several files with Ctrl, Shift or Ctrl+A to process only them, or to take them off the list
  with Delete.
- The interface is in English or Russian. It starts in the language of Windows.

## Supported files

| Type | Formats |
|---|---|
| Photos | JPEG, PNG, WebP, HEIC, AVIF, JPEG XL, TIFF, GIF |
| Raw photos | DNG, CR2, CR3, NEF, ARW, RAF, ORF, RW2 |
| Videos | MP4, MOV |

## Good to know

- **Raw files** keep their camera settings, because they are needed to develop the picture. Only
  location, dates, author, serial numbers and Content Credentials are removed.
- **Data tracks in videos** are erased. Action cameras and drones may store GPS there, and phones and
  cameras store sensor data or time codes. Subtitle and chapter tracks count as data too. When only
  some categories are removed, a track that holds one of them is erased as a whole.
- **Changing only what is filled in** also removes what would contradict the new values: old dates
  with a new date, the old place with its city name, and copies of the same field. A video track that
  holds the old place or date is erased.
- **Tracks** can be GPX, KML, TCX, NMEA, IGC, CSV or the Google location history (JSON). They are matched
  by the date each file had before processing. If a file does not say its time zone, the one in the form
  is used. A file without a date, or with no track point within 30 minutes, is not processed and gets a
  red `X`.
- **GIF** cannot hold EXIF, so new values are written as XMP, which fewer programs read.
- **GoPro settings**, which include serial numbers, are erased as one block in the same way.
- **Routes of videos** can be saved if the video holds more than one place. Points without a time are left
  out, unless none has a time.
- **The city** is the nearest one in a list that comes with ExifTool, so it is found without the internet.
  Its name is in English.
- **The same picture** means that the picture and sound data of the copy are equal to those of the
  original. If they differ, the file is marked with an orange `!`. GIF and ORF cannot be checked.
- **What could not be removed** is listed, and the file is marked with an orange `!`. This happens
  with fragmented MP4 files.
- **iPhone HEIC photos** also describe their depth map and portrait masks and store photo styles. That is
  erased with everything, or with "Other", so the blur, light and style can no longer be adjusted. The
  brightness of the HDR layer stays, because it is needed to show the picture.
- **AI labels** are the notes that a picture was made or changed by AI: the IPTC source type, Content
  Credentials (C2PA) and the prompts of Stable Diffusion, ComfyUI and InvokeAI. They are removed with
  everything, or with "Other". Invisible watermarks in the picture itself, such as SynthID, are
  neither found nor removed.
- **Content Credentials** can only be removed as a whole, so they also go if only the author is removed
  and they name one. Cameras write them too, so they count as an AI label only if they mention AI.
- **HDR and motion photos**: removing everything from a JPEG also removes what is stored behind the
  picture, such as the HDR layer or the short video of some phones.
- **Raw files of another brand**: a Sony raw file cannot be given the make Canon, because its camera
  settings would break. The program shows an error and makes no copy.
- **File names** follow the camera only if a make is filled in, and are kept otherwise, even if they
  contain a date. Samsung and Pixel names are made of the date; without one the file becomes
  `photo-001`. Pixel names are in UTC, as on the phone. New Canon cameras give videos longer names than
  the classic `MVI_0001.MP4` used here.
- **`photo-001`, `video-002`** and so on say nothing about the shot. Such files are saved without
  subfolders, whose names may also contain a date.
- **Files that differ only in the extension**, such as a raw file with its JPEG or the photo and the
  video of a Live Photo, get the same number and date.
- **Clipboard**: Ctrl+C takes only finished copies, never originals. A pasted picture that is not a file
  is kept in the temporary folder as `clipboard-1.png` and deleted when the program closes. Programs
  usually put only the picture itself there, without metadata; to clean a file, copy the file itself.
- **Small pictures** are made by Windows and are not added to its thumbnail cache. HEIC needs the codec
  that Explorer uses too. Raw files without a codec are shown by the picture that the camera stored inside.
- **The map** loads from OpenStreetMap, and place search uses Nominatim. They see which area you
  look at and what you search for. The map goes online only when you open it. If the search cannot be
  reached, cities are found in the built-in list by their English names.
- **Updates**: at each start the program asks GitHub for the number of the latest version, and
  downloads it only if you press "Update". You can turn this off under the version number at the top.
  Apart from that and the map, nothing goes online. Your files never leave the computer.

## Run

Download the archive of the [latest version](https://github.com/Few-Art-Dragon/frogman-app/releases/latest),
unpack it to a folder of your own and start `frogman.exe`. Keep the `exiftool` folder next to it. The
program is not signed, so Windows may warn about an unknown publisher.

If the program says that ExifTool stopped working, move it to a folder whose path has only Latin letters.

When a new version is out, the program offers to update itself. That works from version 0.4.0 on and
needs a folder that you can write to. Settings and templates are kept.

Turn on `In "Send to" menu` to send files from Explorer: right-click, then "Send to" (on Windows 11
under "Show more options"). Turn it off and on again if you move the program, and off before you
delete it. For very many files, send their folder instead.

The output folder, the chosen action, file names and the language are remembered in
`%APPDATA%\frogman\settings.json`. Your templates are stored in `%APPDATA%\frogman\templates.json`,
map images in `%LOCALAPPDATA%\frogman\tiles`.

## License

[MIT](LICENSE), except for the software below.

## Third-party software

- [ExifTool](https://exiftool.org) 13.68 by Phil Harvey does the reading and writing. It is shipped
  unmodified under the same terms as Perl (Artistic License or GPL). Its license files are in
  `exiftool\exiftool_files`, its source is at https://github.com/exiftool/exiftool.
- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
