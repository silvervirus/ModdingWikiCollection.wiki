using Xbox Save file Converter(Run As Admin )
## Subnautica
>
![image](https://github.com/user-attachments/assets/2929120f-f513-4561-a9d0-47deb6880926)
>

##BelowZero
>
![image](https://github.com/user-attachments/assets/36cdde58-d103-4035-a6d9-cc05bcdb0c68)

Json files 

BelowZero 

> `{
>  "Name": "Subnautica: Below Zero",
>  "PackageName": "UnknownWorldsEntertainmen.SubnauticaBelowZero_bh1f6rvenfkm2",
>  "BaseNonXboxSaveLocation": "C:\\Users\\Cookay\\Desktop\\bz\\",
>  "FileTranslations": [
>    {
>      "NonXboxFilename": "${SaveSlot}\\\\${FileName}",
>      "XboxFileID": "${FileName}",
>      "ContainerName1": "${SaveSlot}",
>      "ContainerName2": "${SaveSlot}",
>      "NamedRegexGroups": [
>        "(?<SaveSlot>slot[0-9]+)",
>        "(?<FileName>[\\w,-.]+)"
>      ]
>    }
>  ]
>}`

>
##Subnautica 

> `{
> "Name": "Subnautica",
>  "PackageName": "UnknownWorldsEntertainmen.GAMEPREVIEWSubnautica_bh1f6rvenfkm2",
>  "BaseNonXboxSaveLocation": "C:\\Users\\Cookay\\Desktop\\saves\\",   <---replace this inside the program or do it manually
>  "FileTranslations": [
>    {
>      "NonXboxFilename": "${SaveSlot}\\\\${FileName}",
>      "XboxFileID": "${FileName}",
>      "ContainerName1": "${SaveSlot}",
>      "ContainerName2": "${SaveSlot}",
>      "NamedRegexGroups": [
>        "(?<SaveSlot>slot[0-9]+)",
>        "(?<FileName>[\\w,-.]+)"
>     ]
>    }
>  ]
>}`