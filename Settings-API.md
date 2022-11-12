Helpful pages: 
- JS types: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures (JS is not strongly typed but let's be certain of what values are expected and retrieved)

***

BLANK FORMAT BELOW

***

# \<Settings\> 

## ```/<deleteAllData()/>```
- Delete all of the app’s data, including everything in RNFS.
- All data are stored in DocumentDirectoryPath/LessonPlans, so we delete the lesson plans folder and all files will be recursively deleted. 
- Using RNFS.unlink() with the filepath "DocumentDirectoryPath/LessonPlans"

### Signature
``` static deleteAllData(): Boolean ```

### Returns
- It will return a boolean of True if the deletion was successful  

***
