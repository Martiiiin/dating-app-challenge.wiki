This is the final project of an Udemy course, which is about building an API with ASP.NET and a single page application (SPA) with Angular (v8). The project is about building a simple, but fully functional, dating app.

When completed, users should be able to register, login (using JWT), observe a list of candidates that match a set of parameters fixed by the users, update their profile, read other people's profiles, upload photos, send messages to and receive messages from other users, and like other users.

For database connection and data manipulation, we use ENTITY FRAMEWORK (an object-relational mapper). For user-wise data manipulation, we make use or the IDENTITY module (both of them are included as part of the ASP.NET framework).

For storing images, we have made use of a cloud storage service (Cloudinary), which we interfaced with .NET via an API provided by Cloudinary itself.

We have also made use of policies to allow the selected users of the app to have admin or moderator roles. This way, the images uploaded by users need for validation before other users can actually see them. The moderators are the ones who can, via a photo moderation panel, validate photos uploaded by other users. Admins can change the roles of other users.

We used several complementary resources to build this project like Bootstrap for styling, NGX-Boostrap for dynamic Boostrap components made in Angular (Boostrap uses JQuery by default) among others.

## This is the index page of the project, what an unlogged user sees by default.
![Home](https://i.ibb.co/kc2dfZj/intro.png)

## When a user signs-in, she gets redirected to a page showing possible candidates. Here we logged in as Lola
![List](https://i.ibb.co/wpx75nX/matches.png)

## The profile page for the logged-in user, which she can update at will
![Profile](https://i.ibb.co/TKcHHsX/profile.png)

## The photos tab, where the user can update and delete photos, as well as set a photo as her main
![Profile photos](https://i.ibb.co/7rW61Jb/profile-photos.png)

## The logged-in user changed her main photo
![Profile photo changed](https://i.ibb.co/Q8rgsYC/profile-photos2.png)

## The user just uploaded two photos, which a moderator has to validate before other users can see them
![Photo pending validation](https://i.ibb.co/PZnVYkG/pending-validation.png)

## The messaging system. Lola is sending a couple of messages to Duke
![Messaging](https://i.ibb.co/JvC783p/messaging.png)

## We log-in as Duke to see that we got some unread messages from Lola
![Messaging 2](https://i.ibb.co/Sc7ryrc/messaging-2.png)

## Duke responds to Lola's messages
![Messaging 3](https://i.ibb.co/xLQP1fH/messaging-3.png)

## The admin panel, where we can change user privileges
![Admin](https://i.ibb.co/pRLxPYZ/admin.png)

## Observing the privileges of user Annmarie
![Admin 2](https://i.ibb.co/0cy8Jdz/admin-2.png)

## Photo validation panel. Duke recently uploaded a photo featuring the Joker
![Photo validation](https://i.ibb.co/xSzGPYv/photo-validation.png)

## Let's validate it by clicking on "Accept"
![Photo validated](https://i.ibb.co/q9Yg2Gn/photo-validated.png)

## Now other users can see this new photo, also Duke can set it as its main
![Photo validated 2](https://i.ibb.co/Bf4X35G/photo-validated2.png)






