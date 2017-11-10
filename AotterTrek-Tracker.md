# AotterTrek Tracker #
1. engage entity when enter the post
  ```objective-c
  [[ATTracker sharedAPI] ATTrackEngageEntityWithId:@"<entity id>" //required
                           title:@"<title>"
                           type:<ATTrackerType>
                       reference:@"<reference>"
                             url:@"<url>"
                        coverImg:@"<cover image url>"
                   publishedDate:[NSDate date]
                      categories:@[@"tech", @"news"]];
  ```
example.
```
 [[ATTracker sharedAPI] ATTrackEngageEntityWithId:@"testPostId"
                                                type:ATTrackerTypePOST
                                               title:@"im  atitle"
                                           reference:@"test-reference"
                                                 url:@"http://agirls.aotter.net"
                                            coverImg:@"http://placehold.it/300x300"
                                       publishedDate:[NSDate date]
                                          categories:@[@"imCategoryTest"]];
```
  
  #### entity


  | Variable      | Type         | description     | 
  | ------------- | ------------ | :----------: | 
  | id            | String       |     required field     | 
  | title         | String       |         | 
  | reference     | String       |         | 
  | url           | String       |         | 
  | img           | String       |         | 
  | publishedDate | NSDate         |         | 
  | categories    | NSArray<NSString *>     |         | 
  | ATTrackerType | enum  | POST, PLACE, GAME, VIDEO, MUSIC||
  
  
2. exist entity when leave the post (optional)
  ```objective-c
  [[ATTrack sharedAPI] ATTrackExitEntityWithId:@"<entity id>"]; // required
  ```

3. send entities at any time
  ```objective-c
  [[ATTracker sharedAPI] ATTrackSend];
  ```