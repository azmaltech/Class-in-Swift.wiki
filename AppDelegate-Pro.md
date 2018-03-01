

import UIKit
import CoreData
import Firebase
import FirebaseCore
import FirebaseAuth
import GoogleSignIn

import FBSDKCoreKit
import FBSDKLoginKit





@available(iOS 10.0, *)
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate, GIDSignInDelegate{
    
    var window: UIWindow?
    
    
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        
        FirebaseApp.configure()
        
        GIDSignIn.sharedInstance().clientID = FirebaseApp.app()?.options.clientID
        GIDSignIn.sharedInstance().delegate = self
        
        
        
        FBSDKApplicationDelegate.sharedInstance().application(application, didFinishLaunchingWithOptions: launchOptions)
        
        
        
        window = UIWindow(frame: UIScreen.main.bounds)
        
        window?.backgroundColor = .white
        window?.makeKeyAndVisible()
        
        
        
        
        let layout = UICollectionViewFlowLayout()
        let control = HomeCollectionViewController(collectionViewLayout: layout)
        
        window?.rootViewController = UINavigationController(rootViewController: control)
        
        
        
        
        
        
        // UINavigationBar.appearance().titleTextAttributes = [NSFontAttributeName: UIFont(name: "Arial", size: 30)!]
        
        
        //  UINavigationBar.appearance().titleTextAttributes = [NSFontAttributeName: UIFont(name: "Arial", size: screenWidth / 35)!, NSForegroundColorAttributeName: UIColor.white]
        
        
        /////        UINavigationBar.appearance().barTintColor =  .orange
        /////
        /////       UINavigationBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.white]
        /////       UINavigationBar.appearance().tintColor = .white
        
        
        // UIBarButtonItem.appearance().setBackButtonTitlePositionAdjustment(UIOffsetMake(0, 1.5), for: .default)
        
        //                let screenSize = UIScreen.main.bounds
        //                let screenWidth = screenSize.width
        
        
        // UINavigationBar.appearance().setTitleVerticalPositionAdjustment(5, for: .default)
        
        //  UIBarButtonItem.appearance().setBackButtonTitlePositionAdjustment(UIOffsetMake(-10, 1.5), for: .default)
        
        
        
        
        //        let backImage = UIImage(named: "arrow_left_white") // ?.withRenderingMode(.alwaysOriginal)
        //        UINavigationBar.appearance().backIndicatorImage = backImage
        //        UINavigationBar.appearance().backIndicatorTransitionMaskImage = backImage
        
        //        UIBarButtonItem.appearance().setBackButtonTitlePositionAdjustment(UIOffsetMake(0, 0.0), for: .default)
        
        
        
        //        UITabBar.appearance().tintColor = UIColor.brown
        //
        //        UITabBarItem.appearance().titlePositionAdjustment = UIOffset(horizontal: 0, vertical: -4)
        
        // UITabBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.white]
        
        
        // select "Info.plist" in "project Navigator" add "View controller-based status bar appearance". Next select "Value" to "NO"
        //application.statusBarStyle = .lightContent
        
        
        
        
        
        
        return true
    }
    
    
    
    
    func sign(_ signIn: GIDSignIn!, didSignInFor user: GIDGoogleUser!, withError error: Error!) {
        if let err = error {
            print("Failed to log into Google: ", err)
            return
        }
        
        print("Successfully logged into Google", user)
        
        guard let idToken = user.authentication.idToken else { return }
        guard let accessToken = user.authentication.accessToken else { return }
        let credentials = GoogleAuthProvider.credential(withIDToken: idToken, accessToken: accessToken)
        
        Auth.auth().signIn(with: credentials, completion: { (user, error) in
            if let err = error {
                print("Failed to create a Firebase User with Google account: ", err)
                return
            }
            
            guard let uid = user?.uid else { return }
            print("Successfully logged into Firebase with Google", uid)
        })
    }
    
    func application(_ app: UIApplication, open url: URL, options: [UIApplicationOpenURLOptionsKey : Any] = [:]) -> Bool {
        
        ////
        let sourceApplication =  options[UIApplicationOpenURLOptionsKey.sourceApplication] as? String
        let annotation = options[UIApplicationOpenURLOptionsKey.annotation]
        
        let googleHandler = GIDSignIn.sharedInstance().handle(url, sourceApplication: sourceApplication, annotation: annotation )
        
        let facebookHandler = FBSDKApplicationDelegate.sharedInstance().application (app, open: url, sourceApplication: sourceApplication, annotation: annotation )
        
        return googleHandler || facebookHandler
        
        ///
        
        
        
        
        //       return GIDSignIn.sharedInstance().handle(url,
        //                                          sourceApplication: options[UIApplicationOpenURLOptionsKey.sourceApplication] as! String!,
        //                                          annotation: options[UIApplicationOpenURLOptionsKey.annotation])
        
        
        
        
    }
    
    
    
    
    //    func application(_ application: UIApplication, open url: URL, options: [UIApplicationOpenURLOptionsKey : Any])
    //        -> Bool {
    //            return GIDSignIn.sharedInstance().handle(url,
    //                                                     sourceApplication:options[UIApplicationOpenURLOptionsKey.sourceApplication] as? String,
    //                                                     annotation: [:])
    //    }
    //
    
    
    //    func application(_ application: UIApplication, open url: URL, sourceApplication: String?, annotation: Any) -> Bool {
    //        return GIDSignIn.sharedInstance().handle(url,
    //                                                 sourceApplication: sourceApplication,
    //                                                 annotation: annotation)
    //    }
    //
    
    
    
    
    
    
    
    
    
    func applicationWillResignActive(_ application: UIApplication) {
        // Sent when the application is about to move from active to inactive state. This can occur for certain types of temporary interruptions (such as an incoming phone call or SMS message) or when the user quits the application and it begins the transition to the background state.
        // Use this method to pause ongoing tasks, disable timers, and invalidate graphics rendering callbacks. Games should use this method to pause the game.
    }
    
    func applicationDidEnterBackground(_ application: UIApplication) {
        
        // Use this method to release shared resources, save user data, invalidate timers, and store enough application state information to restore your application to its current state in case it is terminated later.
        // If your application supports background execution, this method is called instead of applicationWillTerminate: when the user quits.
        
        
        
        
        
    }
    
    func applicationWillEnterForeground(_ application: UIApplication) {
        // Called as part of the transition from the background to the active state; here you can undo many of the changes made on entering the background.
    }
    
    func applicationDidBecomeActive(_ application: UIApplication) {
        // Restart any tasks that were paused (or not yet started) while the application was inactive. If the application was previously in the background, optionally refresh the user interface.
    }
    
    func applicationWillTerminate(_ application: UIApplication) {
        // Called when the application is about to terminate. Save data if appropriate. See also applicationDidEnterBackground:.
        // Saves changes in the application's managed object context before the application terminates.
        self.saveContext()
    }
    
    // MARK: - Core Data stack
    
    lazy var persistentContainer: NSPersistentContainer = {
        /*
         The persistent container for the application. This implementation
         creates and returns a container, having loaded the store for the
         application to it. This property is optional since there are legitimate
         error conditions that could cause the creation of the store to fail.
         */
        let container = NSPersistentContainer(name: "SeventyDoors")
        container.loadPersistentStores(completionHandler: { (storeDescription, error) in
            if let error = error as NSError? {
                // Replace this implementation with code to handle the error appropriately.
                // fatalError() causes the application to generate a crash log and terminate. You should not use this function in a shipping application, although it may be useful during development.
                
                /*
                 Typical reasons for an error here include:
                 * The parent directory does not exist, cannot be created, or disallows writing.
                 * The persistent store is not accessible, due to permissions or data protection when the device is locked.
                 * The device is out of space.
                 * The store could not be migrated to the current model version.
                 Check the error message to determine what the actual problem was.
                 */
                fatalError("Unresolved error \(error), \(error.userInfo)")
            }
        })
        return container
    }()
    
    // MARK: - Core Data Saving support
    
    func saveContext () {
        let context = persistentContainer.viewContext
        if context.hasChanges {
            do {
                try context.save()
            } catch {
                // Replace this implementation with code to handle the error appropriately.
                // fatalError() causes the application to generate a crash log and terminate. You should not use this function in a shipping application, although it may be useful during development.
                let nserror = error as NSError
                fatalError("Unresolved error \(nserror), \(nserror.userInfo)")
            }
        }
    }
    
    }


