# Front Matter properties
If you don't know what these are, check the Jekyll [documentation](https://jekyllrb.com/docs/front-matter/).

A Tailsite post file looks like:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
date: 2022-01-01
title: Welcome To Jekyll
description: You’ll find this post in your '_posts' directory. Go ahead and edit it and re-build the site to see your changes.
image: "https://dummyimage.com/720x400/000000/00ffaa.svg&text=Welcome+to+Jekyll"
optimized_image: "https://dummyimage.com/720x400/000000/00ffaa.svg&text=Welcome+to+Jekyll"
category: blog
tags:
  - jekyll
  - tailsite
  - tailwind css
author: ajpalok
---

bla bla bla
```

Below is a full list of the template Front Matter properties explained:

#### `date`
Type: _datetime_

The post publishing date. Format: YYYY-MM-DD hh:mm:ss

Example:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
date: 2022-01-01 23:48:05
...
---
```

#### `layout`
Type: _string_

The layout file that will be used. The template has only one valid layout for posts, which is post.

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
layout: post
...
---
```
#### `title`
Type: _string_

The post title.

Example:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
title: Welcome to the desert of the real
...
---
```

#### `description`
Type: _string_

The post description. It's used in the home and category pages, in meta description tag for SEO purposes and for social media sharing.

Example:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
description: >-
  Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
  tempor incididunt ut labore et dolore magna aliqua.
...
---
```

#### `image`
Type: _url_

The featured image. It's used in the home and category pages and for social media sharing.

**Tip**: Use a media server to provide images for your website, like Cloudinary

_Obs_: The recommended image resolution is 720x400

Example:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
image: https://dummyimage.com/720x400/000000/00ffaa.svg&text=Welcome+to+Jekyll
...
---
```

#### `optimized_image`
_(Optional)_

Type: _url_

The optimized featured image. Set a smaller image to appear in the home and category pages, they will load faster.

In case there is no optimized_image set, the pages show the one in the image property.


Example:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
optimized_image: https://dummyimage.com/720x400/000000/00ffaa.svg&text=Welcome+to+Jekyll
...
---
```

#### `category`
Type: _string_

Only one category is allowed. Make sure to create a <category>.md file in category directory if it's a new one.

Example:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
category: blog
...
---
```

#### `tags`
Type: _list_

A list of the post keywords. It's used in the home, category and tags pages, and as meta keywords for SEO purposes.

Example:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
tags:
  - welcome
  - blog
...
---
```

#### `author`
_(Optional)_

Type: _string_

The post author. Set the author filename used in the _authors folder.

Every time you create a new author, make sure to create a file in there too.

Leave it blank if there is no author.

Example:

```
# _posts/2022-01-01-welcome-to-jekyll.md
---
...
author: ajpalok
...
---
```
