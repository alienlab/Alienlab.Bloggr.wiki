# Alienlab.Bloggr

Lightweight and simple blogging engine for Sitecore.

## Convention Over Configuration

Bloggr is just a set of templates, views, conventions and event handlers.

### BloggrHome template

All the bloggr items are stored inside this item. 

### BloggrPage template

Abstract template, BloggrHome an BloggrPost derive from it to get BloggrText field. Not really required, but more like stock template for non-blog posts e.g. Contacts, About.

### BloggrPost template

Defines a blog post inside BloggrHome. BlogPosts can be structured in any way beneath the BloggrHome item - inside folders or not, with any names. 

* __Display Name is used for blog title
* BloggrAuthor points to the item of the author
* BloggrDescription is a short blog description that is shown in the search and blog feed.
