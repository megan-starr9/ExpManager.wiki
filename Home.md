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
![](http://i61.photobucket.com/albums/h67/megan_starr9/plugins/new_adminsettings_zpstttreapt.png)
![](http://i61.photobucket.com/albums/h67/megan_starr9/plugins/category_management_zpso8tjpmsi.png)

Additional Forum Setting
![](http://i61.photobucket.com/albums/h67/megan_starr9/admincp_forum_zps28mzesga.png)

### Submission - User side
Submission Dialog
![](http://i61.photobucket.com/albums/h67/megan_starr9/new_submit_dialog_zpspm2pbsd4.png)

Users can also mark previously awarded threads without submitting
![](http://i61.photobucket.com/albums/h67/megan_starr9/new_mark_dialog_zpsme2r5c1k.png)

Submission View
![](http://i61.photobucket.com/albums/h67/megan_starr9/plugins/new_usercp_zpsw9wdh9mz.png)
(styles can be set in templates based on submitted/approved/awarded)
![](http://i61.photobucket.com/albums/h67/megan_starr9/plugins/new_usercp_reqested_zpsr1btburs.png)
(With request sent to Moderators)

### Submission - Mod Side
Approve/Deny Threads
![](http://i61.photobucket.com/albums/h67/megan_starr9/plugins/new_modcp_zpsnbnrcbai.png)

Submissions go to special section of User Edit in ModCP for custom granting of EXP
(Occurs when Auto-award is turned off globally or if number of threads is not set for a Category)
![](http://i61.photobucket.com/albums/h67/megan_starr9/plugins/new_modcp_userspecific_zpsnrhzvptm.png)
All of a user's submissions can also be viewed from this screen

## Improvements
**V1** Usernames, ModCP user profile link, Edit Categories - COMPLETE

**V2** Modify EXP submission, Mod Permission (Group specific)