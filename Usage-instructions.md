## Usage Instructions

#### Importing

```objc
#import <FPPicker/FPPicker.h>
```

#### Opening Files

```objc
// To create the object
FPPickerController *fpController = [[FPPickerController alloc] init];

// Set the delegate
fpController.fpdelegate = self;

// Ask for specific data types. (Optional) Default is all files.
fpController.dataTypes = [NSArray arrayWithObjects:@"text/plain", nil];

// Select and order the sources (Optional) Default is all sources
fpController.sourceNames = [[NSArray alloc] initWithObjects: FPSourceImagesearch, FPSourceDropbox, nil];

// You can set some of the in built Camera properties as you would with UIImagePicker
fpController.allowsEditing = YES;

// Allowing multiple file selection
fpController.selectMultiple = YES;

// Limiting the maximum number of files that can be uploaded at one time.
fpController.maxFiles = 5;


/* Control if we should upload or download the files for you.
 * Default is yes. 
 * When a user selects a local file, we'll upload it and return a remote url
 * When a user selects a remote file, we'll download it and return the filedata to you.
 */
//fpController.shouldUpload = NO;
//fpController.shouldDownload = NO;

// Display it.
[self presentViewController:fpController animated:YES completion:nil];
```

#### Saving Files

```objc
// To create the object
FPSaveController *fpSave = [[FPSaveController alloc] init];

// Set the delegate
fpSave.fpdelegate = self;

// Ask for specific data mimetypes. (Optional) Default is all files.
fpController.dataTypes = [NSArray arrayWithObjects:@"text/plain", nil];

// Select and order the sources (Optional) Default is all sources
//fpSave.sourceNames = [NSArray arrayWithObjects: FPSourceCamera, FPSourceCameraRoll, FPSourceDropbox, FPSourceFacebook, FPSourceGmail, FPSourceBox, FPSourceGithub, FPSourceGoogleDrive, FPSourceImagesearch, nil];

// Set the data and data type to be saved.
fpSave.data = [[NSData *alloc] init] ;
fpSave.dataType = @"text/plain";   
//alternative: fpSave.dataExtension = @"txt"

//optional: propose the default file name
fpSave.proposedFilename = @"AwesomeFile";

// Display it.
if (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPad){
    UIPopoverController *popoverControllerA = [UIPopoverController alloc];    

    // You can set the delegate of the popover to be the FPPicker if you want FPPicker to report 
    // when the popover has been dismissed as a cancel
    popoverControllerA.delegate = fpSave;
    self.popoverController = [popoverControllerA initWithContentViewController:fpSave];
    popoverController.popoverContentSize = CGSizeMake(320, 520);
    [popoverController presentPopoverFromRect:[sender frame] inView:self.view permittedArrowDirections:UIPopoverArrowDirectionAny animated:YES];
} else {
    [self presentViewController:fpSave animated:YES completion:nil];
}
```

### Delegate Functions

####FPPickerControllerDelegate

```objc
- (void)FPPickerController:(FPPickerController *)picker didFinishPickingMediaWithInfo:(NSDictionary *)info;
```

- Keys in the info dictionary
    - FPPickerControllerFilename
        - the NSString of the filename 
        - e.g: `202342304.jpg`
    - FPPickerControllerMediaType 
      - the UTType of the file 
      - e.g: `public.image`
    - FPPickerControllerMediaURL
      - The local location of the file.
      - e.g: `assets-library://asset/asset.JPG?id=1000000001&ext=JPG`
    - FPPickerControllerRemoteURL 
      - The URL for the file. 
      - e.g: https://www.filepicker.io/api/file/we9f3kf93qls0)
    - (When Possible) FPPickerControllerOriginalImage 
      - The UIImage
      - e.g: `<UIImage: 0x8a37730>`
    - (When Possible) FPPickerControllerKey
        - The S3 key if the developer has set up Amazon S3 account at Filepicker.io
            - e.g: JENAoTrDSPGFMrdxMd2R_photo.jpg


```objc
- (void)FPPickerController:(FPPickerController *)picker didPickMediaWithInfo:(NSDictionary *)info;
```
- OPTIONAL (since version 2.4.6)
- Keys in the info dictionary
    - (When Possible) FPPickerControllerThumbnailImage 
    - The UIImage
    - e.g: `<UIImage: 0x8a37730>`   
  
```objc
- (void)FPPickerControllerDidCancel:(FPPickerController *)picker
```

```objc
- (void)FPPickerController:(FPPickerController *)picker didFinishPickingMultipleMediaWithResults:(NSArray *)results;
```
- OPTIONAL
- Called when multiple select is enabled. Returns an Array of NSDictionary objects that have keys identical to those in `didFinishPickingMediaWithInfo:`
- Note that the individual files will still trigger didPickMediaWithInfo, to allow you to start processing successful uploads in the background.

####FPSaveControllerDelegate Methods


```objc
- (void)FPSaveController:(FPSaveController *)picker didFinishPickingMediaWithInfo:(NSDictionary *)info;
```
didFinishPickingMediaWithInfo happens when the save action has completed.

* IMPORTANT NOTE: Info is an empty dictionary; nothing is being passed back 

```objc
- (void)FPSaveControllerDidCancel:(FPSaveController *)picker;
```
- Happens when the user cancels the save. If FPSaveController:didError is not implemented, it is also triggered when an error happens.

```objc
- (void)FPSaveControllerDidSave:(FPSaveController *)picker;
```
- OPTIONAL (since version 2.4.6)
- Didsave happens when the user chooses where to save.

```objc
- (void)FPSaveController:(FPSaveController *)picker didError:(NSDictionary *)info;
```
- OPTIONAL (since version 2.4.6)
- didError happens when an error happens.



####List of all sources:

- Complete Listing
    - FPSourceCamera
        - The Local Camera
        - Open: "image/jpeg", "image/png"
        - Save: nil
    - FPSourceCameraRoll
        - The Local Photos
        - Open: "image/jpeg", "image/png", "video/quicktime"
        - Save: "image/jpeg", "image/png"
    - FPSourceDropbox
        - www.dropbox.com
        - Open: "\*/*"
        - Save: "\*/*"
    - FPSourceFacebook
        - www.facebook.com
        - Open: "image/jpeg"
        - Save: "image/*"
    - FPSourceGmail
        - www.gmail.com
        - Open: "\*/*"
        - Save: nil
    - FPSourceBox
        - www.box.com
        - Open: "\*/*"
        - Save: "\*/*"
    - FPSourceGithub
        - www.github.com
        - Open: "\*/*"
        - Save: nil
    - FPSourceGoogleDrive
        - drive.google.com
        - Open: "\*/*"
        - Save: "\*/*"
    - FPSourceImagesearch
        - Flickr Public Domain Image Search
        - Open: "image/jpeg"
        - Save: nil
    - FPSourceInstagram
        - www.instagram.com
        - Open: "image/jpeg"
        - Save: nil
    

## Common tips

1. #### The App builds, but crashes: 

  ```
  Terminating app due to uncaught exception 'NSInternalInconsistencyException', reason: 'No JSON parsing functionality available'
  'NSInvalidArgumentException', reason: '-[UIImageView setImageWithURLRequest:placeholderImage:success:failure:]:
  ```

  These are likely because JSONKit or AFNetworking are not linked. One fix for this is to add  `-all_load` to `Build Settings/Other Linker Flags`. This will link the libraries that Filepicker needs.

2. #### The app doesn't build: `Duplicate symbol _AFURLEncodedStringFromStringWithEncoding` or similar

  You probabably are using AFNetworking. Since Filepicker depends on it, the compiler is adding AFNetworking twice and complaining. If you have a similar `Duplicate symbol` issue, it may be that you are using `JSONkit` or `MBProgressHUD`.

  While this issue seems to be solved for [XCode 4.4 Developer Preview 5 and beyond](https://github.com/CocoaPods/CocoaPods/issues/322), the solution is to use the filepicker library without external libraries, then adding your own.

    This issue was present for v1.0.0, but should be fixed from now on. Please report this to ios@filepicker.io

3. #### The app builds, but crashes when I try to present the modal
  It may be that you haven't set your apikey as it's checked the first time it's loaded.
   - Go to www.filepicker.io and register.
  - In your application's info.plist, add the following key/value:
  
  ```
  Key: "Filepicker API Key"
  Value: YOUR_API_KEY (that you got from registering)
  ```
4. #### I'm using a popover in iPad and the login screens look terrible.

Our ability to deliver mobile pages is partly dependent on the service itself. Some have no mobile page at all. Others examine the user agent string and return the iPad version, not a popover friendly one. I've had good luck changing my user-agent string for a couple services.

Add this to your `AppDelegate.m`

```objc
/* 
 * This makese the login screens look much nicer on iPad
 */
+ (void)initialize {
    // Set user agent (the only problem is that we can't modify the User-Agent later in the program)
    NSDictionary *dictionary = [[NSDictionary alloc] initWithObjectsAndKeys:@"Mozilla/5.0 (iPhone; CPU iPhone OS 5_0 like Mac OS X) AppleWebKit/534.46 (KHTML, like Gecko) Version/5.1 Mobile/9A334 Safari/7534.48.3", @"UserAgent", nil];
    [[NSUserDefaults standardUserDefaults] registerDefaults:dictionary];
}
```
