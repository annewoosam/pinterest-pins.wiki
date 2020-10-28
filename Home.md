Welcome to the pinterest-pins wiki!

A repository for analyzing items pinned by fans.

Pinterest offers a way to research items based on visuals. You can use an extension on a browser to convert almost any image or article to a pin and save it to a board. Interested users then drill down to learn more on a topic, from simple images to quick overviews to detailed how-to-instructions. Words and images are combined this way. Pinterest sends e-mails when an item is pinned, noting what board the pin was on and providing an image.

The model we will use to report on these email insights:

```sh
pin_id,	channel_name,	board_name,	email_date,	image_url, image_name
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

Here is the link for the Goggle Chrome extension:
https://chrome.google.com/webstore/detail/pinterest-save-button/gpdjojdkbbmdfjfahjcgigfpmkopogic?hl=en

Here are some key Pinterest Audience Insights as of October 27, 2020:
|Category|Subcategory|%|
|------|-------|-----|
|Device|	iPhone|	34|
|Device| iPad  | 5|

|Device|Android Mobile|33|
|Device|Android Tablet|	<5|
|Device|	Mobile Web|	24|
|Device	|Web	|26|
|Device - Category|	Mobile|	91|
|Device - Category|	Tablet|	<9|
|Device - Category|	Desktop|	26|
|Top Metro|	Los Angeles| 	6|
|Top Metro|	New York |	6|
|Top Metro|	Dallas-Ft. Worth|	4|
|Top Metro|	Chicago|	4|
|Top Metro|	Atlanta|	3|
|Top Metro	|Houston|	3|
|Top Metro|	San Francisco - Oakland - San Jose|	3|
|Top Metro	|Philadelphia|	2|
|Top Metro - Region|	South|	10|
|Top Metro - Region|	West|	9|
|Top Metro - Region|	East	|8|
|Top Metro - Region|	Midwest	|4|
|Gender	|Male| 	25|
|Gender|	Female	|69|
|Gender	|Customer |unspecified|	6|
|Age	|18-24	|31|
|Age|	25-34|	26|
|Age|	35-44	|17|
|Age	|45-54|	13|
|Age|	55-64|	8|
|Age|	65+|	5|
|Categories & Interests|	home decor|	69|
|Categories & Interests	|education	|63|
|Categories & Interests|	entertainment|	62|
|Categories & Interests|	diy and crafts	|62|
|Categories & Interests|	art|	56|
|Categories & Interests|	women's fashion	|47|
|Categories & Interests|	food and drinks|	44|
|Categories & Interests|	beauty	|41|
|Categories & Interests	|gardening	|31|
|Categories & Interests|	event planning |	29|
|Categories & Interests|	health|	28|
|Categories & Interests	|travel	|27|
|Categories & Interests|	sport	|26|
|Categories & Interests|	design	|23|
|Categories & Interests|	quotes|	23|
|Categories & Interests|	wedding|	21|
|Categories & Interests	|electronics|20|
|Categories & Interests	|parenting|	19|
|Categories & Interests	|animals	|14|
|Categories & Interests|	architecture|	11|
|Categories & Interests	|vehicles|	7|
|Categories & Interests	|men's fashion|	7|
|Categories & Interests|	finance	|<1%|
|Categories & Interests|	children's fashion|	<1%|
		
Sourced/recategorized from: https://analytics.pinterest.com/audience-insights/?tab=pinterest&audience_1=pinterest___impression_plus_engagement		



