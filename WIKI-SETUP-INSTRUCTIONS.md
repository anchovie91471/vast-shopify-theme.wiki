# GitHub Wiki Setup Instructions

This document provides step-by-step instructions for setting up the VAST GitHub Wiki using the content in the `wiki-drafts/` directory.

---

## Overview

The wiki documentation has been extracted from the main README.md into 9 separate wiki pages:

1. **Home.md** - Wiki landing page with navigation
2. **Getting-Started.md** - Installation and setup guide
3. **Development-Guide.md** - Development workflow and tools
4. **Build-and-Deployment.md** - Building and deployment
5. **Features-Reference.md** - All theme features
6. **Whats-Included.md** - Complete file reference
7. **Accessibility-Features.md** - WCAG compliance details
8. **SEO-Features.md** - SEO optimization documentation
9. **Architecture.md** - Project structure and conventions

---

## Setup Steps

### Step 1: Enable Wiki on GitHub

1. Go to your GitHub repository: `https://github.com/anchovie91471/vast-shopify-theme`
2. Click **Settings** tab
3. Scroll down to **Features** section
4. Check the box next to **Wikis** to enable the wiki
5. Click **Save changes**

### Step 2: Clone the Wiki Repository

GitHub wikis are separate git repositories. Clone the wiki repo:

```bash
# Navigate to a temporary directory (outside your main repo)
cd ~/temp

# Clone the wiki repository
git clone https://github.com/anchovie91471/vast-shopify-theme.wiki.git

# Navigate into the wiki repo
cd vast-shopify-theme.wiki
```

### Step 3: Copy Wiki Pages

Copy all markdown files from your main repo's `wiki-drafts/` directory to the wiki repo:

```bash
# Copy all wiki pages (adjust path to your main repo)
cp ~/path/to/vast-shopify-theme/wiki-drafts/*.md .

# Don't copy README-NEW.md or WIKI-SETUP-INSTRUCTIONS.md
rm README-NEW.md WIKI-SETUP-INSTRUCTIONS.md 2>/dev/null || true
```

You should now have these files in your wiki repo:
- Home.md
- Getting-Started.md
- Development-Guide.md
- Build-and-Deployment.md
- Features-Reference.md
- Whats-Included.md
- Accessibility-Features.md
- SEO-Features.md
- Architecture.md

### Step 4: Commit and Push

```bash
# Add all markdown files
git add *.md

# Commit the changes
git commit -m "Initial wiki setup with comprehensive documentation"

# Push to GitHub
git push origin master
```

### Step 5: Verify Wiki Pages

1. Go to your GitHub repository
2. Click the **Wiki** tab
3. Verify all pages appear in the sidebar
4. Test navigation links between pages

---

## Step 6: Update Main README

Replace the current README.md in your main repository with the condensed version:

```bash
# Navigate back to your main repository
cd ~/path/to/vast-shopify-theme

# Backup current README (optional)
cp README.md README-OLD.md

# Replace with condensed version
cp wiki-drafts/README-NEW.md README.md

# Commit the change
git add README.md
git commit -m "docs: condense README and migrate detailed docs to Wiki"
git push origin main
```

---

## Step 7: Clean Up (Optional)

After confirming the wiki is working:

```bash
# Remove wiki-drafts directory from main repo
rm -rf wiki-drafts/

# Remove backup README (if you created one)
rm README-OLD.md

# Commit cleanup
git add .
git commit -m "chore: remove wiki-drafts after successful wiki setup"
git push origin main
```

---

## Wiki Navigation Structure

The wiki pages are cross-linked for easy navigation:

**Home Page (Landing):**
- Links to all 8 documentation pages

**All Documentation Pages:**
- "← Back to Home" link at bottom
- "Next Steps" section with links to related pages
- Cross-references to related documentation throughout content

---

## Updating Wiki Content

To update wiki content in the future:

```bash
# Clone the wiki repo (if you haven't already)
git clone https://github.com/anchovie91471/vast-shopify-theme.wiki.git
cd vast-shopify-theme.wiki

# Edit markdown files
nano Getting-Started.md

# Commit and push changes
git add Getting-Started.md
git commit -m "Update getting started guide"
git push origin master
```

Changes appear immediately on the GitHub wiki after pushing.

---

## Wiki URLs

After setup, your wiki will be accessible at:

- **Main Wiki**: `https://github.com/anchovie91471/vast-shopify-theme/wiki`
- **Individual Pages**: `https://github.com/anchovie91471/vast-shopify-theme/wiki/Page-Name`

Example URLs:
- Home: `https://github.com/anchovie91471/vast-shopify-theme/wiki`
- Getting Started: `https://github.com/anchovie91471/vast-shopify-theme/wiki/Getting-Started`
- Features: `https://github.com/anchovie91471/vast-shopify-theme/wiki/Features-Reference`

---

## Troubleshooting

### Wiki not appearing after enabling

Wait a few minutes for GitHub to initialize the wiki. Try creating a dummy page through the web interface first.

### Links not working

GitHub wiki links use the format `[Link Text](Page-Name)` where `Page-Name` matches the markdown filename without `.md` extension. The links in the provided files are already correctly formatted.

### Changes not showing

Make sure you pushed to the correct branch (`master` for wiki repos, not `main`).

---

## Benefits of This Approach

✅ **Cleaner README** - Main README is now ~200 lines instead of 810
✅ **Better Organization** - Documentation organized into logical sections
✅ **Easier Maintenance** - Update specific sections without touching entire README
✅ **Better Navigation** - Wiki sidebar provides quick access to all pages
✅ **Separate Git History** - Wiki changes don't clutter main repo history
✅ **User-Friendly** - GitHub wikis have clean, accessible UI
✅ **SEO-Friendly** - Wiki pages are indexed by search engines

---

## Next Steps

After completing wiki setup:

1. Update any external links that point to specific README sections
2. Add a link to the wiki in your repository's description
3. Consider adding a wiki link to your demo store footer
4. Share the wiki URL with contributors and users

---

## Questions?

If you run into any issues during setup, please open an issue in the main repository.
