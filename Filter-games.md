Finding games is one of the main reasons for using a chess database software.
Let's look at some common usages.

## Filter bar
Searching for games of certain players is common. Simply enter the name(s) in the _Game List window_'s filter bar. Only the games where all the words are included in the tags [White] or [Black] will be displayed.  
[![](images/filter_bar_01.png)](images/filter_bar_01.png)  
In the above images we entered _carlsen naka_ and found the games played between Carlsen and Nakamura.
We can observe that the search is partial and is case insensitive (_Nakamura_ is matched by _naka_).
Enclosing terms in double quotes perform a full, case sensitive search (_Nakamura, Hikaru_ is NOT matched by _"Nakamura"_ or _"Nakamura, Hikaru"_ but only by the exact _"Nakamura, Hikaru"_)  
[![](images/filter_bar_02.png)](images/filter_bar_02.png)  
Special parameters can be used to restrict matching to a specific tag. In the above screen shot _white carlsen_ requires that the [White] tag includes _carlsen_. We can see that both 1.d4 (11 victories, 4 loss) and 1.e4 (7 victories, 1 loss) were very effective against Naka. On the other hand, when Carlsen played as black, Naka had two victories starting with 1.Nf3.

For tags like [Date] or [Elo] it is also possible to specify a threshold:
- _2013.06.13_ search for games played on or after June 13, 2013
- _>2013.06.13_ search for games games played on or after June 13, 2013
- _<2013.06.13_ search for games games played on or before June 13, 2013
- _>2100_ search for games were both played have an elo equal or above 2100
- _<2100_ search for games were both played have an elo equal or below 2100

## Structured search
#### Header


## Filter by current position

#### _Performance_
To improve the speed of searches, particularly for current position searches, compacting the database is recommended.  
Games are treated as immutable data to ensure reliability and prevent data loss in case of errors.  
They are not overwritten, instead a new version is added to the database.  
[[Compacting the database|Manage-databases#compacting-databases]] reduce the amount of unused space, resulting in faster searches.
