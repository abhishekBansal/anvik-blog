# Anvik Studio Blog

The site behind [blog.anvik.studio](https://blog.anvik.studio). GitHub Pages builds it with Jekyll on every push to `main`.

# Write a post

1. Add `_posts/YYYY-MM-DD-short-title.md`. The address becomes `/short-title/`.
2. Start it with this block:

   ```yaml
   ---
   title: "The title"
   description: One sentence for search results and link previews.
   image: /assets/images/<post>/cover.png   # 1200x630, optional
   ---
   ```

3. Put its pictures in `assets/images/<post>/`.
4. Push to `main`. The post is live about a minute later.

# Change the apps shown

Edit `_data/apps.yml`. It feeds the home page, the cards under each post and the footer.

# Preview

```bash
bundle install
bundle exec jekyll serve
```

# Hosting

GitHub Pages serves the site. The address comes from the `CNAME` file here and a `blog` CNAME record in Cloudflare that points to `abhishekbansal.github.io`.
