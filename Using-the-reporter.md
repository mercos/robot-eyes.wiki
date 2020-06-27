___The reporter is a simpler way to compare the changes that happen on your site.___

When you run your tests, the first thing that happens is to capture the images of the application at the moment. And the second is to compare with the reference images. If the current one is different from the reference, a new image will be created, containing the difference between the two.

![Diff image example](https://i.imgur.com/BHdKKZC.png)

This is an example of that image that is generated. It is often very intuitive, but sometimes it takes something more complete to understand what has changed on the site. And most of the time it ends up being easier to validate and approve the new images by the reporter than to be opening image by image and running `robot-eyes approve "Test name"`.

Just run `robot-eyes report`, go to `localhost:3000`, and you will probably see a screen similar to this.

![Report map](https://i.imgur.com/5jDAcyx.png)

Choose the best display option for you, and approve the expected changes.

![Side by Side view](https://media.giphy.com/media/XDpmW2d04kfTYWVE23/giphy.gif)