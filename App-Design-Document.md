## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)

---

### App Design

#### Objective
Food Diviner is an App that solve a daily problem(especially for college students in Taiwan) that is "What are we going to have for lunch/dinner". We try to offer the most concise suggestions to users by designing mechanics and "observing" users' behavior(Supervised learning) in the App. The more often they use Food Diviner, the more concise our predictions are!

#### Audience
For now, our target audiences are students(especially NTU & NTUST) based in GongGuan because we only provide restaurants nearby.

#### Experience
1. Sign up and log in via Facebook or email/password
2. A restaurant will jump out
3. Swipe left/right/top to decide if you are interested or not(even take it)
4. We will help you collect the restaurants you liked before
5. Also providing advanced search to help us provide better service

[Back to top ^](#)

---

### Technical

#### Screens
* Login/Signup page
* Main page
* Detailed restaurant page(from Main)
* Detailed restaurant page(from Collecting tableView page)
* Detailed restaurant page(from HaveBeen tableView page)
* Advanced search page
* Collecting tableView page
* Rating tableView page
* HaveBeen tableView page
* Rating page

#### External services
* Pods
  * TETinderPageView
  * AFNetworking
  * SwiftyJSON
  * HCSStarRatingView
  * NVActivityIndicatorView
  * RealmSwift
  * DeviceKit
  * ZLSwipeableViewSwift
  * Firebase/Core
  * Firebase/Database
  * Firebase/Auth

#### Views, View Controllers, and other Classes
* Views
  * RestaurantView
  * RateTableViewCell
  * CollectionTableViewCell
  * BeenTableViewCell
  * CustomizedButton
  * MainButton
  * TextField
  * StickerImageView
  * MultilineLabel

* View Controllers
  * LoginViewController
: Integrate email/password & Facebook log in. The authorization is powered by Firebase.
  * ViewController
: The main view controller of Food Diviner. The restaurant card will be recommended in this viewController, then users can choose to swipe left/right/up(or press buttons below). If you have never signed up before, the first five cards is stored premanantly in local to help us initialize the user's model. Which means, your signed up process will be finished if and only if the first 5 cards are all swiped.
  * DetailRestaurantViewController
: Once users tap on restaurant cards or tableViewCell for more information, DetailRestaurantViewController will show up! We provide information like open time, address, distance from user, price ... and so on. More, there are three kinds of button sets since we want the button sets are different between each other if users enter the DetailRestaurantViewController in different ways(e.g. button sets via main & liked is different)
  * AdvanceSearchViewController
: Users can set some filters here to help them get better experience(more accurate our predictions are) when using Food Diviner! Once weather & transportation are selected, you can't cancel them unless you click clear button. Settings of the filter will be saved in NSUserdefaults() automatically when leaving AdvanceSearchViewController if the settings are complete.
  * CollectionViewController
: There are three tableViews in CollectionViewController, which are CollectTableView, JudgeTableView, BeenTableView. The dataSource of CollectTV is the restaurants that user liked before. The dataSource of JudgeTV is the restaurants that user went before but not rate it yet. The dataSource of BeenTV is the restaurants that user have been before and already rated it! 
  * RatingViewController
: When user selects the cell in JudgeTV, RatingViewController will jump out and ask user to rate!

* Other Classes
  * APIManager
: Powered by Alamofire & SwifyJSON. All of the HTTPRequest of Food Diviner is performed by APIManager except those are related to FIRAuth. Provide a set of delegates which is used in viewController to send results of HTTPRequest to viewController for executing cooresponding actions like updating or re-send the request....
  * TrialHelper
: Check and perform cooresponding actions when actions we want to help users go throught performed by users for the first time.
  * RealmHelper
: Powered by RealmSwift, save & update the data in local. The images of restaurants are not saved in local, we only saved restaurant_id, and using restaurant_id to request the images.
  * DeviceHelper
: Check the screen size of devices and return the classification of the device(e.g. iphone5Family)

#### Data models
* Restaurant
  * var address: String!
  * var cuisine: String!
  * var name: String!
  * var order: String!
  * var phone: String?
  * var price: String!
  * var scenario: String!
  * var time: String?
  * var restaurant_id: NSNumber!
  * var tags: String!
  * var photo: NSData?
  * var image_id: String?
  * var avgRating: NSNumber!
  * var userRating: NSNumber!
  * var lastBeenDate: NSDate!
  * var collectTime: NSNumber!
  * var beenTime: NSNumber!
  * var status: NSNumber!

[Back to top ^](#)