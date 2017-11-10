1. create adNative object
  ```objective-c
     self.myAdNative = [ATAdNative alloc] init];
     
     //initial ad with place and categories(optional)
     [self.myAdNative ATinitWithPlace:@"<myAdPlace>"]:
     
     //set current presenting view controller
     [self.myAdNative ATsetPresnetingViewController:self];

     //set tracking Action button
     [self.myAdNative ATsetTrackingActionButton:self.myButton];
     
     //set delegate if needed
     self.myAdNative.delegate = self;
     
     //fetch Ad data from API
     [self.myAdNative ATfetchAd:^(NSDictionary *adData) {
        dispatch_async(dispatch_get_main_queue(),^{
            //do UI generate/render/update
        });
     }];
  ```
  
2. render adNatvie UI object
  ```objective-c
  //set tracking view
  [self.myAdNative ATsetTrackingView:self.myAdView];
  
  //render adData
  NSDictionary adData = self.myAdNative.AdData;
  if(adData){
    //if fetchAd success, adData contains metadata for rendering
  }
  ```
  
  #### adData 


  | Variable      | Type         | description     | 
  | ------------- | ------------ | :----------: | 
  | adType            | String       |          | 
  | uuid            | String       |          | 
  | title            | String       |          | 
  | text            | String       |          | 
  | sponser            | String       |          | 
  | advertiserName            | String       |          | 
  | img_icon            | String       |    82x82      | 
  | img_icon_hd            | String       |   300x300       | 
  | img_main            | String       |   1200x627       |
  

3. other delegate
  ```objective-c
  @protocal ATAdNativeDelegate.
  
  -(void)ATAdNativeDidReceiveAd:(ATAdNative *)ad;
  -(void)ATAdNativeFetchNoAd:(ATAdNative *)ad;

  ```

4. remove and release
  ```objective-c
     //remove and release data
    [self.myAdNative ATreleaseAd];
  ```