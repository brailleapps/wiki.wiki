Dotify doesn't keep a lot of data. The data that is kept by Dotify are stored as files, except for preferences which are stored in Java preferences.

## Preferences
Dotify uses Java preferences to store basic user preferences. For example, on Windows, Java preferences are stored in Windows Registry. On MacOS it is stored in a file under `~/Library/Preferences`.

## User data
User data is stored in the user's home folder.

- The root of the user's home folder is used to store custom papers.
- Folder `.dotify` is used to store user data, such as templates.

## Cache and temporary files
The temporary files folder is used for the following purposes:
- To store downloaded DTD's (the DTD's are stored in the `url-cache` folder and if these files are removed, offline usage will be impaired)
- Keep metadata about parsed PEF-files
- Keep temporary files while processing