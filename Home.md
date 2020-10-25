Welcome to the pinterest-pins wiki!

A repository for analyzing items pinned by fans.

Pinterest offers a way to research items based on visuals. You can use an extension on a browser to convert almost any image or article to a pin and dave it to a board. Interested users then drill down to learn more on a topic, from simple images to quick overviews to detailed how-to-instructions. Words and images are combined this way. 

The model:

```sh
pin_id, channel_name, e-mail_date, board name, url
```

Pinterest sends e-mails when an item is pined, noting what board the pin was on and providing an image.

To streamline here, building on the Youtube streamlining experience I will now use the templates I created and simple copy them to the pinterest folder, edit them and build the json file to seed the data using the CloudHQ email extension to parse the emails. Note that CloudHQ is freemium and there could be other, cheaper or better alternatives.


