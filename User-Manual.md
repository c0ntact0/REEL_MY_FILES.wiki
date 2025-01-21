
# Warning  
<div align="justify">
If you change the way or the algorithm for renaming files (see Settings), you should not use ReelMyFiles on a data source that will copy the data to a destination where there are already renamed files from the same data source, as the renamed files are duplicates.
</div><br>

# Operation

<figure align="center">
    <img src="manual/General.png"
         alt="General">
</figure>
    <figcaption align="center">The General tab</figcaption>

<div align="justify">
<br>

1. **Projects**: Projects are used to create profiles. When creating a profile, the name of the project that is selected is added to the profile name as a prefix, i.e.:

    \<project name>-\<profile name>

1. **Profiles**: Profiles are the main part of the application's organization.
    1. **Save Profile**: save the profile. In fact, you only need to save the profile when you modify the copy source or destination paths.
    1. **New Profile**: creates a new profile by cloning the current profile.
    1. **Rename Profile**: renames the profile. This does not affect the project associated with the profile.
    1. **Delete Profile**: deletes the profile.
    1. **Change Project**: assigns this profile to the project selected in the project list. To be able to change the project of a profile, the project filter must be turned off.
    1. **Fileter by selected Project**: filters profiles by showing only profiles from the project selected in the project list.
1. **Cameras**: Here you can select the type of source and which folders the application will look at when renaming files.
    1. **Use Camera Folders**
        * **Profile Cameras**: these are the folders related to cameras. These folders must exist somewhere in the source path for the application to decide what to do. There are two methods:
            1. **Include in rename**: files in folders whose path **CONTAINS** one of the selected folders will be renamed.
            1. **Exclude from rename**: files in folders whose path **DOES NOT CONTAIN** the selected folders will be renamed.
    1. **Card from camera**: used when the media comes on a medium that only contains files from one type of camera. There are two modes of operation:
        1. **NOT rename media**: to be used when files already have a unique name, e.g. Sony F55.
        1. **Rename media**: to be used when files do not have a unique name, e.g. Sony FX6, GoPro, Drones, etc.

1. **Source and destination folders**: In the example in figure above, the folder *20230918_br* will be created in the *TestesDestinoReelMyFiles* folder, with all its contents. If “**Add 20230918_br to destination folder.**” is not selected, the *20230918_br* folder will not be created in the *TestesDestinoReelMyFiles* folder and only the contents of the *20230918_br* folder will be copied to the *TestesDestinoReelMyFiles* folder.
</div>
<br>

# Profiles
<div align="justify">
The creation of profiles and what they mean is left to the user's discretion. They can be created per project, so that the user does not need to keep changing the destination folder. However, everything depends on the existing asset management protocol. They can also be created in a generic way taking cameras into account. To do this, a project can be created with a name that does not represent any real specific project.
</div>
<br>

# Ingest Settings

<figure align="center">
    <img src="manual/IngestSettings.png"
         alt="Ingest Settings">
    <figcaption>The Ingest Settings tab</figcaption>
</figure>
<div align="justify">
<br>

In the Ingest Settings tab, extensions and folders that the application will process can be added and removed. In the case of **Camera Folders**, it should be noted that this is the general list from which the folders to be used in each profile will be chosen.<br><br>
These lists can be exported and imported from a JSON document. The document format is as follows (example):

</div>

```
{
  "fileExtensions": ["mov", "mp4", "mxf"],
  "cameras": [
    "CANON_R5C",
    "CANON_R6",
    "GOPROHERO8",
    "MAVIC3_PROCINE",
    "MAVIC_AIR2",
    "SONY_F55",
    "SONY_FX6"
  ]
}
```

<div align="justify">

The **ConformAll** script developed for DaVinci Resolve can import data from these documents. See https://github.com/c0ntact0/DAVINCI_CONFORM_ALL for details.

</div>
<br>

# Reel Operations Tasks List

<div align="justify">

Starting with ReelMyFiles version 2023.1, it is possible to do multiple rename operations at the same time (Multithread). Each task is assigned to a profile, so it is only possible to run one task per profile.

</div>

<figure align="center">
    <img src="manual/ReelOperationsTasksList.png"
         alt="ReelOperationsTaskList">
    <figcaption>The Reel Operations Task List tab</figcaption>
</figure>

<div align="justify">
<br>

In this tab it is possible to monitor the progress of the all Reel Operations tasks.

</div>
<br>

# Settings

The settings window can be accessed from the menu under Application->Settings...

<figure align="center">
    <img src="manual/Settings.png"
         alt="Settings"
         width="100%">
    <figcaption>The Settings window</figcaption>
</figure>

<div align="justify">
<br>

* **Console**
    * **Open console at startup**: opens the monitoring console when the application starts.
    * **Debug Events**: shows application events. This option is aimed at programmers and IT personnel.
    * **Console follows the main window**: when the main window is moved, the console remains pressed against it on the right side.
* **Profiles**
    * **Save on exit**: saves changes to profiles when you exit the application.
    * **Save in change**: saves modifications to profiles when a value is changed.
    * **Make new current profile**: when a new profile is created, this becomes the selected profile.
* **Operations**
    * **Use post-checksum**: checksums each file when it is copied.
    * **Use pre-checksum**: If the file already exists at the destination, it performs a checksum to confirm whether the file is really the same.
    * **Hash Algorithms**: The application supports two hashing algorithms, **xxHash64** and **MD5**. You shouldn't change this setting unless you know what you're doing.       
        * **Rename files**: hash algorithm to generate unique file names.       
        * **Checksum**: hash algorithm to use in checksums.        
    * **Rename hash generator**:         
        * **From filepath+file modification date (faster)**: generates the unique name using the file path and its modification date to generate the hash. It is faster, and is safe if you are sure that the paths and modification dates of the files are unique.      
        * **From file (best but slower)**: generates the unique name by hashing the file itself. This technique guarantees that the name is unique as long as the binary content of the file is unique. It is the safest but slowest way as the hash generator has to read the entire file bit by bit.     

* **UI**
    * **Font size**: configures the font size used in the application. May not apply to all windows.       
    * **Theme**: color theme to use in the application.  

<br>
The **Open Settings Folder** button opens the folder where the application configuration files are located. This way it becomes easy to copy these files from one computer to another in order to maintain the same configuration on all of them.
</div>
<br>

# Checksum operations and unique name generation

## Understanding the checksum

<div align="justify">
This part of the manual is more didactic than operational. In any case, as they say, knowledge has no place!<br><br>

Checksumming is a technique for confirm if two files are exactly the same. The technique involves algorithms called hash algorithms that use mathematical functions, usually based on modular arithmetic (see [here](https://pt.wikipedia.org/wiki/Aritm%C3%A9tica_modular)), to create a sequence of bits (zeros and ones), which are expected to be unique. This sequence will be the same for both files, if the sequence of bits (zeros and ones) that constitute the files themselves is the same. The greater the number of bits used by the algorithm (not to be confused with the number of bits in the files, i.e. their size), the greater its reliability and the lower the probability of collisions that compromise the checksum, but that increases the complexity of the mathematics operations which takes more processing time. It is not within the scope of this manual to explain what hash function collisions are, but for those interested here is a link on the subject: [Hash functions](https://pt.wikipedia.org/wiki/Fun%C3%A7%C3%A3o_hash). What is important to know is that these collisions, in the specific case of file comparison, happen more frequently when we are comparing a file against thousands or millions of other files (one-to-many comparison). An easy-to-understand example is deduplication algorithms, which have to guarantee, in huge storage areas, that no files are the same, even if they have different names.<br><br>
In the case of this application, checksums are made between two files (one-to-one comparison), which reduces the possibility of collisions and therefore the use of lighter algorithms is acceptable.
</div>


## Unique names generation

<div align="justify">

If the asset management protocol is coherent and avoids repetition of paths, the use of **From filepath+file modification** to create the unique name is recommended (see Settings).<br><br>
If you choose to use a hash of the file to generate the unique name, it is advisable to use the same algorithm for generating the name and for the checksum. This is because if the algorithms are the same, the hash generated for the name, from the source file, can be used in the checksum to compare with the hash generated from the destination file, thus avoiding the generation of a new hash of the source file, saving processing time.

</div>