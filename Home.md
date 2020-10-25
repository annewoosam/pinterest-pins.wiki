Welcome to the pinterest-pins wiki!

A repository for analyzing items pinned by fans.

Pinterest offers a way to research items based on visuals. You can use an extension on a browser to convert almost any image or article to a pin and save it to a board. Interested users then drill down to learn more on a topic, from simple images to quick overviews to detailed how-to-instructions. Words and images are combined this way. Pinterest sends e-mails when an item is pinned, noting what board the pin was on and providing an image.

The model we will use to report on these email insights:

```sh
pin_id, channel_name, e-mail_date, board name, url
```
To streamline here, building on the YouTube streamlining experience I will now use the templates I created and simple copy them to the Pinterest folder, edit them and build the json file to seed the data using the CloudHQ email extension to parse the emails. Note that CloudHQ is freemium and there could be other, cheaper or better alternatives.

Compared to the first YouTube iteration my development process is simpler and I start from within a virtual environment:

```sh
(env) $ cd pinterest-pins
(env) $ pip install flask
(env) $ pip install flask_sqlalchemy
(env) $ pip install psycopg2
(env) $ pip freeze > requirements.txt
(env) $ git add crud.py data model.py requirements.txt seed_database.py server.py templates
(env) $ git commit -a -m "initial commit"
(env) $ git remote add origin YourGitHubRepositoryURLHere
(env) $ git push origin master
```
Then provide username, enter, provide password, enter, edit templates, test graphs, commit new files.



