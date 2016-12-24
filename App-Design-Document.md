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
: Integrate email/password & Facebook log in. Powered the authorization system by Firebase.
  * ViewController
  * DetailRestaurantViewController
  * AdvanceSearchViewController
  * CollectionViewController
  * RatingViewController

* Other Classes
  * APIManager
  * TrialHelper
  * RealmHelper
  * DeviceHelper

#### Data models
* Restaurant

[Back to top ^](#)