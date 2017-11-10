# Set User (optional) #

1. set client user for login / socoial network login
  ```objective-c
  [[AotterTrek sharedAPI] ATUserInitialWithDeviceId:@"<identifierForVendor>"
                                              email:@"<email>"
                                              phone:@"<phone number>"
                                               fbId:@"<fb id>"
                                             gender:YES
                                           birthday:[[NSDateComponents alloc]init]];
  
  ```



2. update userObject for more info updated
  ```objective-c
    [[AotterTrek sharedAPI] ATUserUpdateValue:@"deviceId" 
                                       forKey:ATUserKeyDeviceID];
  ```
  
    
  #### enum: ATUserKey

  | enum  name  | value type         | description     | 
  | ----------- | ------------ | :----------: |
  | ATUserKeyDeviceID    | NSString       |   requird field, identifierForVendor    |
  | ATUserKeyAdId    | NSString       |        |
  | ATUserKeyEmail    | NSString       |        |
  | ATUserKeyPhone    | NSString       |        |
  | ATUserKeyFbId    | NSString       |        |
  | ATUserKeyGender    | BOOL       | male for YES       |
  | ATUserKeyBirthday    | NSDateComponets       |        |

3. remove user when the client user logout.
  ```objecrtive-c
    [[AotterTrek sharedAPI] ATUserRemoveUser];
  ```