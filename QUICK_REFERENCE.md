# Quick Reference - Documentation Setup

## 🚀 Get Started in 2 Minutes

### 1. Install Dependencies
```bash
cd talenthium_docs
pip install -r requirements.txt
```

### 2. Start Development Server
```bash
mkdocs serve
```

### 3. Open Browser
Visit: `http://localhost:8000`

---

## 📝 Common Commands

### Development
```bash
# Start dev server (auto-reload on file changes)
mkdocs serve

# Serve on specific port
mkdocs serve -a localhost:8080

# Build for production
mkdocs build

# Clean build
mkdocs build --clean

# Check for build issues
mkdocs build --strict
```

### Deployment (GitHub Pages)
```bash
# Deploy to GitHub Pages
mkdocs gh-deploy

# Deploy with custom repo
mkdocs gh-deploy -r upstream
```

### Docker
```bash
# Build Docker image
docker build -t talenthium-docs .

# Run Docker container
docker run -p 8000:8000 talenthium-docs

# Build and run
docker build -t talenthium-docs . && docker run -p 8000:8000 talenthium-docs
```

---

## 📁 File Structure

```
talenthium_docs/
├── docs/                          # Documentation content
│   ├── index.md                  # Home page
│   ├── faq.md                    # FAQ
│   ├── contributing.md           # Contributing guide
│   ├── getting-started/
│   ├── platform/
│   ├── developer-guide/
│   ├── recruiter-guide/
│   ├── mentor-guide/
│   ├── admin-guide/
│   ├── architecture/
│   └── stylesheets/
│       └── extra.css             # Custom styles
├── mkdocs.yml                    # Configuration
├── requirements.txt              # Dependencies
└── README.md                     # Setup guide
```

---

## 🎨 Customization Quick Tips

### Change Theme Color
Edit `mkdocs.yml`:
```yaml
theme:
  palette:
    primary: indigo          # Change this
    accent: cyan             # Or this
```

Available colors: red, pink, purple, indigo, blue, cyan, teal, green, lime, yellow, orange, brown, grey, blue-grey

### Add Custom CSS
Create `docs/stylesheets/custom.css` and add to `mkdocs.yml`:
```yaml
extra_css:
  - stylesheets/extra.css
  - stylesheets/custom.css
```

### Change Logo
Edit `mkdocs.yml`:
```yaml
theme:
  logo: path/to/logo.png      # Add logo path
  favicon: path/to/favicon.ico # Add favicon
```

### Update Site Info
Edit `mkdocs.yml`:
```yaml
site_name: Your Site Name
site_description: Your description
site_url: https://your-domain.com
repo_url: https://github.com/your-org/repo
repo_name: repo-name
```

---

## 📚 Writing Documentation

### Create New Page
1. Create `.md` file in appropriate folder
2. Add to navigation in `mkdocs.yml`
3. Write content in Markdown

### Markdown Cheatsheet

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold** and *italic*

[Link text](https://example.com)

- Bullet point
- Another point

1. Numbered list
2. Another item

`inline code`

```python
# Code block
print("Hello, World!")
```

!!! note "Title"
    Note content here

| Column 1 | Column 2 |
|----------|----------|
| Data     | Data     |

> Quote text
```

### Admonition Types
```markdown
!!! note "Note"
!!! warning "Warning"
!!! danger "Danger"
!!! tip "Tip"
!!! success "Success"
!!! question "Question"
!!! failure "Failure"
!!! bug "Bug"
!!! example "Example"
```

---

## 🔍 Troubleshooting

### Port Already in Use
```bash
# Use different port
mkdocs serve -a localhost:8081

# Or kill process on port 8000
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Mac/Linux
lsof -i :8000
kill -9 <PID>
```

### Build Fails
```bash
# Clean and rebuild
rm -rf site/
mkdocs build --clean --verbose

# Check for syntax errors
mkdocs build --strict
```

### Live Reload Not Working
```bash
# Restart server
mkdocs serve --livereload

# Or use watch mode
mkdocs serve --watch
```

---

## 🌐 Deployment Guide

### GitHub Pages (Easiest)
```bash
# Prerequisites: Git repo with main branch
mkdocs gh-deploy
# Documentation deployed to gh-pages branch
```

### Netlify
1. Connect GitHub repo to Netlify
2. Set build command: `mkdocs build`
3. Set publish directory: `site`
4. Deploy!

### Docker (Any Server)
```bash
# Build image
docker build -t docs:latest .

# Push to registry
docker tag docs:latest your-registry/docs:latest
docker push your-registry/docs:latest

# Run on server
docker run -d -p 80:8000 your-registry/docs:latest
```

### AWS S3 + CloudFront
```bash
# Build
mkdocs build

# Sync to S3
aws s3 sync site/ s3://your-bucket/docs/

# Invalidate CloudFront
aws cloudfront create-invalidation --distribution-id YOUR_ID --paths "/*"
```

### Vercel
1. Connect GitHub repo
2. Set build command: `pip install -r requirements.txt && mkdocs build`
3. Set publish directory: `site`
4. Deploy!

---

## 📊 Documentation Status

| Component | Status |
|-----------|--------|
| Configuration | ✅ Complete |
| Home Page | ✅ Complete |
| Getting Started | ✅ Complete |
| Platform Docs | ✅ Complete |
| Developer Guide | ✅ Complete |
| Recruiter Guide | ✅ Complete |
| Mentor Guide | ✅ Complete |
| Admin Guide | ✅ Complete |
| Architecture | ✅ Complete |
| Custom Styling | ✅ Complete |
| Theme Setup | ✅ Complete |

---

## 💡 Pro Tips

1. **Search**: Use built-in search to find content
2. **Keyboard Shortcuts**: Press `/` to open search
3. **Dark Mode**: Click theme toggle in top right
4. **Mobile**: Fully responsive on all devices
5. **Performance**: Built-in caching for fast loading
6. **SEO**: Material for MkDocs is SEO optimized
7. **Analytics**: Add Google Analytics in mkdocs.yml
8. **Comments**: Integrate Disqus or similar

---

## 📞 Getting Help

- **Material for MkDocs Docs**: https://squidfunk.github.io/mkdocs-material/
- **MkDocs Documentation**: https://www.mkdocs.org/
- **Markdown Guide**: https://www.markdownguide.org/
- **Python Package**: `pip install mkdocs-material`

---

## ✨ What's Next?

1. ✅ Review all documentation pages
2. ✅ Customize colors and branding
3. ✅ Deploy to your preferred platform
4. ✅ Share with team and gather feedback
5. ✅ Set up CI/CD for automatic updates
6. ✅ Add analytics to track usage
7. ✅ Plan regular documentation updates

---

**Documentation Setup Complete! 🎉**

Happy documenting! 📚
