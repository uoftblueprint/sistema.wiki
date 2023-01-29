> So you've got your local storage call to RNFS all set up in LessonPlanService.js, but want to test if it actually works or not. The ideal way to do this would be by using Jest, but for now here's an alternative way to test.

1. Import LessonPlanService (or just an individual function) into App.js
2. Call your functions inside MainNavigator, make sure the console.logs return something valuable
3. Check outputs in the Metro server Terminal window!

For example; here's how I tested Local.js in App.js!

<img width="524" alt="Screenshot 2023-01-29 at 8 24 20 AM" src="https://user-images.githubusercontent.com/34625981/215329184-6771060b-abb5-43ad-98dc-2547a2f3ebb8.png">
<img width="526" alt="Screenshot 2023-01-29 at 8 21 15 AM" src="https://user-images.githubusercontent.com/34625981/215329025-f4772f25-a7d9-4567-8c6b-e28adea64071.png">
<img width="511" alt="Screenshot 2023-01-29 at 8 21 29 AM" src="https://user-images.githubusercontent.com/34625981/215329033-a23a1590-b1be-4b7b-9fb6-96f2661047d4.png">

Using readDirectory() from Local.js is a fast way of making sure your files are all there in your directory, so use that a lot to view your internal storage details!
