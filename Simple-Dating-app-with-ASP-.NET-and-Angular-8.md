This is the final project of an Udemy course, which is about building an API with ASP.NET and a single page application (SPA) with Angular (v8). The project is about building a simple, but fully functional, dating app.

When completed, users should be able to register, login (using JWT), observe a list of candidates that match a set of parameters fixed by the users, update their profile, read other people's profiles, upload photos, send messages to and receive messages from other users, and like other users.

For database connection and data manipulation, we use ENTITY FRAMEWORK (an object-relational mapper). For user-wise data manipulation, we make use or the IDENTITY module (both of them are included as part of the ASP.NET framework).

For storing images, we have made use of a cloud storage service (Cloudinary), which we interfaced with .NET via an API provided by Cloudinary itself.

We have also made use of policies to allow the selected users of the app to have admin or moderator roles. This way, the images uploaded by users need for validation before other users can actually see them. The moderators are the ones who can, via a photo moderation panel, validate photos uploaded by other users. Admins can change the roles of other users.

![Home](https://i.ibb.co/kc2dfZj/intro.png)

![List](https://i.ibb.co/wpx75nX/matches.png)

![Profile](https://i.ibb.co/TKcHHsX/profile.png)

![Profile photos](https://i.ibb.co/7rW61Jb/profile-photos.png)

![Profile photo changed](https://i.ibb.co/Q8rgsYC/profile-photos2.png)

![Photo pending validation](https://i.ibb.co/PZnVYkG/pending-validation.png)

![Messaging](https://i.ibb.co/JvC783p/messaging.png)

![Messaging 2](https://i.ibb.co/Sc7ryrc/messaging-2.png)

![Messaging 3](https://i.ibb.co/xLQP1fH/messaging-3.png)

![Admin](https://i.ibb.co/pRLxPYZ/admin.png)

![Admin 2](https://i.ibb.co/0cy8Jdz/admin-2.png)

![Photo validation](https://i.ibb.co/xSzGPYv/photo-validation.png)

![Photo validated](https://i.ibb.co/q9Yg2Gn/photo-validated.png)

![Photo validated 2](https://i.ibb.co/Bf4X35G/photo-validated2.png)






