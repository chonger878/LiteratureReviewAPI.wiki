Each graph is rendered with connections going from parent articles to child articles (child articles are articles that cite the parent). These connections are arrows (usually) going from top to bottom.

Each node works as a link to the source article, and, upon hovering, shows a tooltip with the author, year of publication, publisher, and the number of articles that cite it.

[![Tooltip](https://cdn.discordapp.com/attachments/674507197467590656/740084141822836776/unknown.png)](https://scholar.google.com/scholar?hl=en&as_sdt=0,5&cluster=11741766459931279286)

Clicking the box will take you to the Google Scholar page with all versions of the article, for example: [Information Theory and Statistical Mechanics](https://scholar.google.com/scholar?hl=en&as_sdt=0,5&cluster=11741766459931279286)

Clicking in the whitespace area of the graph will take you to an SVG of the graph for zoomed-in viewing. (makes reading large graphs easier)
Right-clicking and `Open link in a new tab` will take you to a data-url where you can save the SVG if you wish.
*This will probably only work on Chrome*

Articles at the top are usually the oldest articles and often the most influential. You can further identify important papers by looking at their color.

![Color key](https://chonger878.github.io/LiteratureReviewAPI/search/key.png)

Bluer articles are most relevant, while red/orange/yellow articles are least relevant,
brighter articles (yellow, green, cyan) are most cited while darker articles (red/purple/dark blue) are not very cited.

*NOTE: Depending on your settings, the same article can be given different colors due to different interpretations of how relevant it is.*

## Example
![Graph image](https://raw.githubusercontent.com/chonger878/LiteratureReviewAPI/master/src/electron/src/graph.svg)

*Graph for the query `Information Theory`*

In this Graph, 2 publications of *A Mathematical Theory of Communication* happened to be interpreted as different articles. This is not very common, but it emphasizes to us that it was probably pretty important. We get further evidence of its importance by it being in the top row, and being, at a minimum, an indirect parent to all the other articles except one (*Information Theory and Reliable Communication*).

We can see that *Information Theory and Statistical Mechanics* and the left version of *A Mathematical Theory of Communication* are both about equally relevant, and *A Mathematical Theory of Communication* is the most cited (indicated by its brighter color). 

Note that although *A Mathematical Theory of Communication*'s greenish-blue may appear less blue than *Information Theory and Statistical Mechanics*'s greyish-blue, that's largely due to the "blueness" being overpowered by the "brightness" which for slightly above-average relevancy articles, makes them go from purple to greyish-blue to light-green.