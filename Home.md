TroubleShooting
---------------

Exception when dragging drive letter onto winmd5

Windows 8 and 10 add a System Volume Information folder to the root of a drive when it gets inserted. This folder is not accessible by windm5, so when it tries to find all files on the disk it fails to access this folder and throws an exception. This makes a dialog appear. 

You can either just drag the files you want to verify into winmd5 (be aware the paths will lose their leading '\') 
or 
Remove those system folders from the drive and stop your instance of windows from adding them back. 
https://www.getusb.info/how-to-delete-and-keep-system-volume-information-folder-off-flash-drives/

