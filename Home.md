# EXP Manager Plugin [http://www.mybb.com/](Mybb)

## Installation
Simply download the files and paste into the **/inc/plugins folder** of your Mybb installation!

## Functionality

This plugin allows the user to create EXP (Reputation) Categories with specified properties.
Based on these properties, moderators can approve threads submitted by users to each category and the system can automatically distribute the correct EXP points.

### Category Properties
**Name** Self-explanatory

**Rules** A description of the award

**Number of Threads**  If this is set, that means that a set number of threads need to be approved before EXP can be given for this category.  If the award has a set number (I.E. 10 Threads with other members) then set this.  Otherwise, leaving it 0 will allow you to custom-select the threads to be finalized in the award.

**Exp Amount**  Amount of EXP awarded

**Include Thread IDs** This applies to the comments on the reputation award.  If this is checked, then the comments will include the thread IDs applied to the award.  The format is as such - "(IDs: #, #, #)"

**Duplicates Allowed**  If this is checked, then threads can be submitted to this category as well as any other.  Unchecking this box will say that, once threads are submitted for this award, they cannot be submitted to any other awards with this option also unchecked.

## Screenshots

### Admin CP
Plugin Options
![](http://i61.photobucket.com/albums/h67/megan_starr9/plugins/settings_zpsrya6jh4q.png)
![](http://i61.photobucket.com/albums/h67/megan_starr9/plugins/category_management_zpso8tjpmsi.png)

Additional Forum Setting
![](http://i61.photobucket.com/albums/h67/megan_starr9/admincp_forum_zps28mzesga.png)

### Submission - User side
Submission Dialog
![](http://i61.photobucket.com/albums/h67/megan_starr9/032c7466-2165-46a9-beb1-a198e614a35a_zps21heehpa.png)

CP Link
![](http://i61.photobucket.com/albums/h67/megan_starr9/usercp_nav_zpsimm5h7as.png)

Submission View
![](http://i61.photobucket.com/albums/h67/megan_starr9/usercp_submitted_zpsdohnpadr.png)
(styles can be set in templates based on submitted/approved/awarded)

### Submission - Mod Side
CP Link
![](http://i61.photobucket.com/albums/h67/megan_starr9/modcp_nav_zps5czviaku.png)

Approve/Deny Threads
![](http://i61.photobucket.com/albums/h67/megan_starr9/modcp_submitted_zpsmttxyj2j.png)

### Approval/Awarding Process
Thread Number for "Join a Group" was set to 1.  So, when single thread was approved, EXP was awarded
![](http://i61.photobucket.com/albums/h67/megan_starr9/usercp_granted_zps7a6xejpe.png)
![](http://i61.photobucket.com/albums/h67/megan_starr9/auto_exp_zpsnp9sjx9n.png)

Thread Number for "Meet 25 Members" was set to 0.  So EXP cannot be auto-awarded!
When User Submits and Mod Approves, UserCP shows as approved but not granted 
![](http://i61.photobucket.com/albums/h67/megan_starr9/usercp_approved_zpsmubytoik.png)

Submissions go to special section of User Edit in ModCP for custom granting of EXP
![](http://i61.photobucket.com/albums/h67/megan_starr9/mod_profile_link_zpsuptttxxb.png)
![](http://i61.photobucket.com/albums/h67/megan_starr9/modcp_complicated_exp_award_zpsojp2hdjb.png)
![](http://i61.photobucket.com/albums/h67/megan_starr9/auto_exp2_zpsyrng6c5b.png)
![](http://i61.photobucket.com/albums/h67/megan_starr9/all_exp_awarded_zpsukybuw2z.png)

## Improvements
**V1** Usernames, ModCP user profile link, Edit Categories - COMPLETE

**V2** Modify EXP submission, Mod Permission (Group specific)

**Further on** Better Category management x.x