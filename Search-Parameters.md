# Main parameters
## Search Depth
### (default: 8)
The number of articles extensively searched (each looking at ~20 other articles per [page](#Query-Pages))
## Minimum Relevance
### (default: 0.5)
The threshold for plotting an Article on the Graph.

If 0, all articles are added to the graph. If 1, only the most relevant AND highly cited articles are added to the graph (sometimes this results in zero articles).
## Allow Unconnected Nodes
### (default: false)
Toggle for if nodes not connected to any other nodes are shown in the Graph
## Force Query
By using Force Query instead of the regular search, it forces the app to search Google Scholar instead of using a cache where available. This is only recommended if you're looking for articles written very recently.
## Abort
This will stop the graph traversal mid-search. (It may take a minute before it's done terminating)
# Advanced Settings
## Query terms
### `<*query> Author:<name>`
By searching with the term `author:` followed by the name you want to search for (multiple times for multiple names) you can more finely search a specific author. You can optionally put a query string before specifying the author's name(s)
(searches are not case sensitive)
### examples:
```
automata author:John author:Conway
```
```
author:Stephen author:Hawking author:Leonard author:Mlodinow
```
## Depth Weight & Depth Magnitude
### (both: default: 0.5)
Determines how much emphasis is given to how many recursive searches it takes to get to an article from the initial search, like "how many clicks away" it would be, as well as how far down the screen. 
## Initial Breadth (default: 5/10)
Of the first 10 articles, how many are immediately deemed relevant and thus searched
## Query Pages
### (default: 1)
Number of pages to load for each article query (each page includes 20 relevant articles)
## Maximum Depth
### (default: 10)
Determines the upper bound for [Search Depth](#Search-Depth)