# Build Your Digital Collection with CollectionBuilder

Welcome! 🎉 This tutorial will guide you through creating a digital collection website using **CollectionBuilder**—a framework that transforms metadata into beautiful, searchable websites with maps, timelines, and visualizations.

You'll work entirely in **GitHub Codespaces** (a cloud-based development environment), so no software installation is required!

## About the Psychiana Collection

This tutorial uses demo data from the **Psychiana Digital Collection** at the University of Idaho Library. Psychiana was a popular 20th-century mail-order "New Thought" religion founded by Frank B. Robinson in Moscow, Idaho (1928-1948). The collection includes 66 items: photographs, radio programs, advertisements, and correspondence.

Explore the full collection: https://www.lib.uidaho.edu/digital/psychiana/

---

## 🚀 Step 1: Open GitHub Codespace

Let's get started by opening your development environment!

1. Click the **Code** button (green button at the top of this repository)
2. Click the **Codespaces** tab
3. Click **Create codespace on main**
4. Wait for the Codespace to load (this may take 1-2 minutes)

Once your Codespace opens, you'll see VS Code running in your browser with a terminal at the bottom!

---

## ✍️ Step 2: Sign Your Work

Let's make your first commit by adding your name to the configuration file.

1. In the Codespace file explorer (left sidebar), open `_config.yml`
2. Find line 30 that says `author: CollectionBuilder`
3. Change it to `author: Your Name` (use your actual name!)
4. **Save the file** (File → Save, or `Ctrl+S` / `Cmd+S`)
5. In the terminal at the bottom, run these commands:

```bash
git add _config.yml
git commit -m "Add my name as author"
git push
```

**Post a comment below once you've pushed your commit!** ⬇️

---

## 📂 Step 3: Explore the Psychiana Metadata

Now let's look at the metadata that drives this collection.

1. In the Codespace, open `_data/psychiana.csv`
2. Look at the columns: `objectid`, `title`, `description`, `format`, `latitude`, `longitude`, etc.
3. Notice how each row represents one item in the collection
4. The `latitude` and `longitude` fields enable map visualizations!

**Question:** How many different `format` types do you see? (Image, Sound, Text, etc.)

---

## ✏️ Step 4: Edit the Metadata

Let's customize one item in the collection.

1. In `_data/psychiana.csv`, find item `psychiana001` (the first row after the header)
2. Edit the `title` field - change it to something new (be creative!)
3. Save the file
4. Commit your changes:

```bash
git add _data/psychiana.csv
git commit -m "Update metadata title"
git push
```

---

## ⚙️ Step 5: Configure Your Site

Now let's configure the site to use the Psychiana metadata.

1. Open `_config.yml` in your Codespace
2. Update these fields:
   - Line 21: `title: Psychiana Digital Collection`
   - Line 23: `tagline: A Mail-Order Religion from Moscow, Idaho`
   - Line 26: `description: "The Psychiana Digital Collection documents Frank B. Robinson's mail-order religion (1928-1948)."`
   - Line 28: `keywords: psychiana; frank b. robinson; new thought; moscow idaho; mail-order religion`
   - Line 37: **`metadata: psychiana`** ← This is the most important change!
3. Save the file
4. Commit your changes:

```bash
git add _config.yml
git commit -m "Configure site for Psychiana collection"
git push
```

---

## 👀 Step 6: Preview Your Collection

Time to see your collection come to life!

1. In the Codespace terminal, run:

```bash
bundle install
```

2. Once that completes, run:

```bash
bundle exec jekyll serve
```

3. Look for a pop-up notification that says "Open in Browser" and click it
   - If you miss it, click the **PORTS** tab (next to TERMINAL) and click the globe icon next to port 4000
4. Explore your collection! Check out the Timeline, Map, and Browse pages

**What's your favorite feature?** Comment below! 💬

---

## 🎨 Step 7: Customize Your About Page

Let's personalize the About page.

1. In your Codespace, open `pages/about.md`
2. Replace the content with information about the Psychiana collection (or make it about your own collection!)
3. Feel free to use markdown formatting: `**bold**`, `*italic*`, lists, links, etc.
4. Save the file
5. **Important:** Stop the Jekyll server in the terminal by pressing `Ctrl+C`
6. Commit your changes:

```bash
git add pages/about.md
git commit -m "Customize About page"
git push
```

---

## 🌐 Step 8: Publish to GitHub Pages

Final step - let's publish your collection to the web!

1. Go to your repository **Settings** → **Pages** (in the left sidebar)
2. Under "Build and deployment", set **Source** to **"GitHub Actions"**
3. Back in your Codespace, open `_config.yml` one more time
4. Update these fields (replace `[username]` and `[repository-name]` with your actual values):
   - Line 11: `url: https://[username].github.io`
   - Line 13: `baseurl: /[repository-name]`
   - Line 15: `source-code: https://github.com/[username]/[repository-name]`
5. Save and commit:

```bash
git add _config.yml
git commit -m "Configure for GitHub Pages"
git push
```

6. Go to the **Actions** tab in your repository
7. Wait for the build to complete (2-5 minutes)
8. Visit your live site at: `https://[username].github.io/[repository-name]`

**🎉 Share your published collection URL below!**

---

## 🏆 Congratulations!

You've successfully:
- ✅ Created a development environment in GitHub Codespaces
- ✅ Edited collection metadata
- ✅ Configured a Jekyll static site
- ✅ Previewed your collection locally
- ✅ Customized content
- ✅ Published to GitHub Pages

### What's Next?

- Add more items to your metadata CSV
- Explore the [CollectionBuilder documentation](https://collectionbuilder.github.io/cb-docs/)
- Customize theme colors in `_data/theme.yml`
- Join the [CollectionBuilder community](https://github.com/CollectionBuilder/collectionbuilder.github.io/discussions)

Thanks for learning with CollectionBuilder! 🚀
