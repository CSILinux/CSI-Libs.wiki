This category comprises functions aimed at facilitating CSI Case Management.

## closeCase()
Takes the case name as an argument and creates a zip file of the specified case folder, including all subfolders containing files. Additionally, it generates an MD5 hash for each file and stores them in a file named "\<zip_file_name\>.md5," archiving it in the zip file.

Zip file naming format: **\<case_name\>-\<YYYYmmdd\>-\<HHMM\>**

## archiveCase()
Takes the case name and utilizes the above function. Additionally, it deletes the case folder.

### Usage Example
```python
from csilibs.case import closeCase, archiveCase

closeCase('osintCase')

# Utilizes the above function and deletes the case Folder
archiveCase('osintCase')
```

## arcIntegrityCheck()
Takes the case archive file path to check its integrity by comparing it with the MD5 file located inside the archive.

```python
from csilibs.case import arcIntegrityCheck

arcIntegrityCheck('/home/csi/Cases/Archive/osintCase-20240103-1310.zip')
```

## importCase()
Takes the case archive file path to reconstruct the case folder by importing it. If the case folder exists, it creates one with a prefix number to avoid overriding the current case folder. This function also checks the integrity of each file.

```python
from csilibs.case import importCase

importCase('/home/csi/Cases/Archive/osintCase-20240103-1310.zip')
```

