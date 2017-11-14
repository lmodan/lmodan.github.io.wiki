# Welcome to the lmodan.github.io wiki!

This site corresponds to the contents _site/_ folder of a locally generated Jekyll site, which is dedicated as a family photo-blog.

The site uses _jekyll-paginate-v2_ as opposed to default _jekyll-paginate_ plugin and hence it cannot be automatically published by merely uploading Jekyll source files to Github.
Plus this site is a multilingual one with both Chinese and English version implemented in a straightforward, but chunky way. The contents is organized as:
```
 |--index.html
 |--assets like /img, /foto the 2 versions EN/ZH of the website could share
 |--en
    |--_posts    
    |--index.html
 |--zh
    |--_posts
    |--index.html
```
And then the language selector could just manipulate with the urls, replacing "/en/" with "/zh/" to switch from EN to ZH for instance. Also with _jekyll-paginate-v2_ the different _index.html_ files in respective folder could then filter and paginate properly using keyword, _locale_, _lang_ or whatever.

In a stupid way of implementation, I have used different headers and footers to correspond to different versions, it could be more elegant is one uses global variables defined in a dictionary.