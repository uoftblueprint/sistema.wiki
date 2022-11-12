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
- Check for JSON using using RNFS.exists and RNFS.readFile, destructure into new object

### Signature
``` static GETLessonPlanSize(name: str): int```

### Returns
- Returns int (0 if file doesn't exist)


## ```getAllLessonPlans```
- Returns an array of LessonPlan names. Does not require the content of each LessonPlan

### Signature
``` static GETLessonPlanSize(name: str): int```

### Returns
- Returns int (0 if file doesn't exist)


## ```setLessonPlanName```
- Rename a lesson plan. Throws an error if the lesson plan doesn’t exist or if renamed to an existing name

### Signature
``` static GETLessonPlanSize(name: str): int```

### Returns
- Returns int (0 if file doesn't exist)


## ```deleteLessonPlan```
- Delete a lesson plan

### Signature
``` static GETLessonPlanSize(name: str): int```

### Returns
- Returns int (0 if file doesn't exist)