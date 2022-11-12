# LessonPlan

## ```setLessonPlan```
- Store a lesson plan on the app’s local backend

### Signature
``` static GETLessonPlanSize(name: str): int```

### Returns
- Returns int (0 if file doesn't exist)

## ```getLessonPlan```
- Creates and returns a LessonPlan object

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