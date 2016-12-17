Components are the "central theme" of Angular. My current website is a single page, so there won't be much navigation elements, but I do want to add a blog page. Based on that, here is the initial stab at a component tree:

```appModule
-- root component
   -- nav/header
   -- mainContent
      -- audit Form
      -- static content
      -- email Form
   -- footer
      -- recent blog posts
   -- blog
      -- blog-post
      -- blog-comments
         -- blog-comment
```