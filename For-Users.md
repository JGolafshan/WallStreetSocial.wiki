## Features
* In-built SQLite database.
* Historical and real-time Reddit submissions/comments.
* Dash integrated for visualization.
* Uses machine learning to identify sentiment, ticker, and stock options. 


## Python Examples
```
from WallStreetSocial.backend import reddit


reddit = reddit.RedditPipe()
reddit.generic_algorithm("WallStreetBets", start="2020-08-03 00:00:00", end="2020-08-03 03:01:40")

```