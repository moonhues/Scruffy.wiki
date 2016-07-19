## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Discover all adoptable dogs under one app. 

#### Audience
* Adopters, fosterers, sponsors, advocates, anyone who loves dogs or want to help. 
* Animal shelters, rescue organizations and pet owners looking for people to adopt, foster and/or sponsor their dogs.

#### Experience

Angie needs to find a new home for her dog Coco. She opens up Scruffy, adds a picture, a description of her dog and her contact details. She then publishes the post and shares it on her social media. 

Tom would like to adopt a dog. He opens up Scruffy and browses the pictures of dogs available for adoption. He spots Coco and taps on Coco’s image to find out more. He is interested to meet Coco and contacts Angie to arrange a visit. 

[Back to top ^](#)

---

### Technical

#### Screens

1. Login - Links to Sign up and Forgot Password. 
2. Sign up. Returns to Login. 
3. Forgot password. Returns to Login.
4. Feeds - browse and like feed, tap to view Feed Details (5), bar button to Profile Index (6)
5. Feed details. Returns to Feeds. 
6. Profile Index - links to Edit Profile(7), Post Index (8), Create Post (10) and Logout (11). Returns to Feeds.
7. Edit profile. Returns to Profile Index. 
8. Post Index - Links to Edit/delete post. Returns to Profile Index.
9. Edit/delete post. Returns to Post Index. 
10. Create post - links to creation screens. Returns to Post Index. 
11. Logout 

#### External services
* Facebook SDK: Login and FB post 
* Google MAPS API - locating pets and events 
* Parse: storing info 
* Chat

#### Views, View Controllers, and other Classes

[Back to top ^](#)

Controllers 

**_controllers_**

* LoginViewController
* FeedsViewController
* PostDetailsViewController
* UserInfoViewController
* PostIndexViewController
* EditPostViewController
* CreatePostViewController 
* ImageCaptureViewController
* GetPetNameViewController
* GetPetDescViewControler

**_Helpers_**
* ErrorHandling
* ParseHelper 
* ParseLoginHelper

**_Views_**
* postTableViewCell 

**_Models_**
* Post

### MVP Milestones

#### Week 1 - ending 8 July
**_planing your app_**
* Wireframes
* Interface builder

#### Week 2 - ending 15 July
**_finishing a usable build_**
* Datamodelling 
* Parse setup 
* Screen transitions 

#### Week 3 - ending 22 July
**_link to backend_**
* CRUD profile 
* CRUD post
* Display profile, post, post info 

#### Week 4  - ending 29 July 
**_test, refine, test_**
* test, test, test 
* refine features
* test, test, test

[Back to top ^](#)

