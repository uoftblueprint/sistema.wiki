# LessonPlan

## ```GETLessonPlanSize```
- This will get the lesson plan size in bytes
- Generate filepath using `name`
- Calls ```RNFS.stat(<filepath>)``` which returns Promise\<StatResult\>
    - Then return `statResult.size` or 0 if file doesn't exist

### Signature
``` static GETLessonPlanSize(name: str): int```

### Returns
- Returns int (0 if file doesn't exist)