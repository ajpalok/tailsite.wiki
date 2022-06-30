# Site
The general settings can be found in `_config.yml`.

#### `name`
Type: _string_

The website name will appear in several places, the most important one is at the header.

Example:

```
# _config.yml
name: Tailsite
```

#### `title`
Type: _string_

The website title is used for SEO purposes and set the home page title.

Example:

```
# _config.yml
title: Tailsite | Template by 2HAAS
```

#### `description`
Type: _string_

The website description is used for SEO purposes only.

Example:

```
# _config.yml
description: >-
  Write an awesome description for your new site here. You can edit this
  line in _config.yml. It will appear in your document head meta (for
  Google search results) and in your feed.xml site description.
```

#### `tags`
Type: _list_

The website tags are used as keywords for SEO purposes.

Example:

```
# _config.yml
tags:
  -Jekyll
  -Template
  -Tailwindcss
  -Tailsite
```

# Advanced
The advanced settings can be found in _config.yml.

#### `baseurl`
Type: _string_

Set the subpath of your site or repository name if using github pages or hosting on a subdirectory, e.g. _/repo_name_ to redirect all pages in _http://username.github.io/repo_name/_. You can leave it blank if not applicable.

```
# _config.yml
baseurl: ""
```

#### `url`
Type: _string_

Set the base hostname and protocol for your site, e.g. https://2haas.com

```
# _config.yml
url: ""
```

# Social
Type: _string_

The social settings can be found in _config.yml. Social media icons appear in the footer of every page. Just set the usernames for the website or leave it blank to disable

```
# _config.yml

github_username: 2HAAS
facebook_username: 2haas
twitter_username: 2haas_tw
instagram_username: 2haas_insta
linkedin_username: 2haas
youtube_username: 2HAAS
```

# Contact

The general settings can be found in `_config.yml`.

#### `email`
Type: _string_

The email is used for the Contact page info.

Leaving this blank won't show Email Address in Contact page.

Example:

```
# _config.yml
contact:
  email: "example@2haas.com" 
```

#### `formspree_form_id`
Type: _string_

The Formspree ID is used in Contact page.

Leaving this blank won't show a Contact form in Contact page. Get the id from [formspree.io](https://formspree.io)

Example:

```
# _config.yml
contact:
  formspree_form_id: xxxxxxxx
```

#### `subject`
Type: _string_

Set the mail subject for formspree.

Example:

```
# _config.yml
contact:
  subject: "Want to contact with you.."
```

#### `address`
Type: _string_

Set the physical address in your contact form.
This is optional, leave it blank for disable

Example:

```
# _config.yml
contact:
  address: 'physical address if you have any to mention, replace that in _config.yml file'

```

# Site permissions

#### `show_hero`
Type: boolean

Show/hide hero in the home page. It accepts the values true or false.

Example with hero:

```
# _config.yml
show_hero: true
```

![Tailsite with Hero post](https://res.cloudinary.com/thaas/image/upload/v1643350435/tailsite_xxncms.png)


Example without hero:

```
# _config.yml
show_hero: false
```

![Tailsite without Hero post](https://res.cloudinary.com/thaas/image/upload/v1643359173/tailsite_without_hero_d3bvwn.png)

#### `author_cover`
Type: boolean

Show/hide cover image in author info page. It accepts the values true or false.

Example with cover image:

```
# _config.yml
author_cover: true
```

# Language
Set the HTML language attribute from `_config.yml` file to improve SEO.

```
# _config.yml
language: "en"
```