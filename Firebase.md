Snipstory is developed using Firebase as a back-end. 
This gives us nice features like real-time data changes, authentication and file uploads.

Most (if not all) firebase requests happen in the redux actions (src/redux/actions.js).

All firebase reference points are available in the helpers/firebase.js file

Suggestion for implementing REST API:
Make sure your data has the same structure or is at least retrievable in the same format (so you don't have to change up the code itself)
  1. Replace all firebase code with the necesarry fetch requests, the way you get data doesn't matter it maps over it anyway.
  2. Create a helper file where you will define all API requests you need and just invoke these in the actions.
    More maintainable + cleaner code

All links that are coming from firebase in the code and database would have to be replaced to.