Helpful pages: 
- JS types: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures (JS is not strongly typed but let's be certain of what values are expected and retrieved)

***

BLANK FORMAT BELOW

***

# \<App Page\> 

## ```/<API Method Name/>```
- Add a description about what the method does
- What ```react-native-fs (RNFS) API(s)``` and/or ```Google Drive API(s)``` does it call? In what order? 
- Are there iOS or Android-only RNFS APIs you might need to be calling here?
- What does it store/modify? What file stucture are you storing the value with in RNFS? 
- What does it retrieve? What file are you looking up in RNFS? Is it ok if it's not there? 
- What does it delete? What file are you deleting in RNFS?

### Signature
``` static functionName(x: string, y: boolean): ReturnType ```

### Returns
- What does it return? In most cases a promise, but if you are retrieving a value, specify the type, or domain of values if applicable  

***

EXAMPLE BELOW (This is not a method we need on the app, it's just a random one I'm using as an example)

***

# LessonPlan

## ```/<GetFeaturedActivityCards()>```
Returns an array of file paths for the themed activity cards featured this month. Finds the activity cards in the Sistema [Curriculum Materials](https://drive.google.com/drive/folders/1dki-Xc9XusQm86IvIjNC23Rv8rtQQTs-) folder and downloads them if they’re not cached.

Using, in order: 

GoogleDriveAPI: 
1. files.list
2. files.get

React Native File System API:
3. moveFile

### Signature
``` GetFeaturedActivityCards(): []```

### Returns
- Returns an array of filepath Strings.
