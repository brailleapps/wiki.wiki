_This section describes data utilized by the software._

Audience: Technical people in the software development team along with others that may help deploy, support and operate the software system.

***

Dotify doesn't keep a lot of data. The data that is kept by Dotify are stored as files, except for preferences which are stored in Java preferences.

## Preferences
Dotify uses Java preferences to store basic user preferences.

The details of the Java preferences store are OS-specific. For example, Java preferences are stored in the Windows Registry on Windows and in a file under `~/Library/Preferences` on MacOS.

## User data
User data is stored in the user's home folder.

- The root of the user's home folder is used to store custom papers.
- Folder `.dotify` is used to store user data, such as templates.

The location of the user's home folder is OS-specific.

## Cache and temporary files
The temporary files folder is used to:
- store downloaded DTD's (the DTD's are stored in the `url-cache` folder and if these files are removed, offline usage will be impaired)
- keep metadata about parsed PEF-files
- keep temporary files while processing

The location of the temporary files folder is OS-specific.