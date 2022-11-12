# LessonPlan

## ```setLessonPlan```
- Store a lesson plan on the app’s local backend
- Saves object to JSON structure as "LESSON_NAME.json" using RNFS.writeFile:
```
{
  "name": "lesson_name",
  "warmup": [
    { "type": "text", "text": "warmup1" },
    { "type": "activity_card", "activity_card": "a1.jpg" }
  ],
  "main_lesson": [],
  "cooldown": [],
  "notes": ["note1", "note2"]
}
```

### Signature
``` static setLessonPlan(lesson: LessonPlan): none```

### Returns
- Returns none

## ```getLessonPlan```
- Creates and returns a LessonPlan object
- Check for JSON using RNFS.exists and RNFS.readFile, destructure into new object

### Signature
``` static getLessonPlan(name: str, filepath: string): int```

### Returns
- Returns int (0 if file doesn't exist)


## ```getAllLessonPlans```
- Returns an array of LessonPlan names. Does not require the content of each LessonPlan
- reads each LessonPlan name using RNFS.readFile

### Signature
``` static getAllLessonPlans(filepath: string): string []```

### Returns
- Returns array

## ```setLessonPlanName```
- Rename a lesson plan. Throws an error if the lesson plan doesn’t exist or if renamed to an existing name
- Uses RNFS.moveFile() with the original filename and the new filename

### Signature
``` static GETLessonPlanSize(old_name: str, new_name): none```

### Returns
- Returns none


## ```deleteLessonPlan```
- Delete a lesson plan using the lesson plan name
- Uses RNFS.unlink() with the filepath and lesson name

### Signature
``` static deleteLessonPlan(name: str): none```

### Returns
- Returns none