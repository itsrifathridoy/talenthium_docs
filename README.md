# Talenthium Documentation

Complete documentation for the Talenthium platform built with Material for MkDocs.

## Quick Start

### Prerequisites
- Python 3.8+
- pip

### Installation

1. **Install dependencies**:
```bash
pip install -r requirements.txt
```

2. **Run development server**:
```bash
mkdocs serve
```

Visit `http://localhost:8000` in your browser.

3. **Build for production**:
```bash
mkdocs build
```

Output will be in the `site/` directory.

## Documentation Structure

```
talenthium_docs/
├── docs/
│   ├── index.md                    # Home page
│   ├── getting-started/            # Getting started guides
│   │   ├── overview.md
│   │   ├── installation.md
│   │   └── quick-start.md
│   ├── platform/                   # Platform information
│   │   ├── users-roles.md
│   │   └── use-cases.md
│   ├── developer-guide/            # Developer documentation
│   │   ├── registration.md
│   │   ├── projects.md
│   │   ├── portfolio.md
│   │   ├── job-applications.md
│   │   ├── mock-interviews.md
│   │   ├── pair-programming.md
│   │   └── mentorship.md
│   ├── recruiter-guide/            # Recruiter documentation
│   │   ├── getting-started.md
│   │   ├── job-postings.md
│   │   ├── candidate-discovery.md
│   │   ├── shortlisting.md
│   │   └── interview-management.md
│   ├── mentor-guide/               # Mentor documentation
│   │   ├── mentor-program.md
│   │   ├── eligibility.md
│   │   └── sessions.md
│   ├── admin-guide/                # Admin documentation
│   │   ├── dashboard.md
│   │   ├── moderation.md
│   │   └── content-management.md
│   ├── architecture/               # Technical documentation
│   │   ├── overview.md
│   │   ├── tech-stack.md
│   │   └── api.md
│   ├── faq.md                      # Frequently asked questions
│   └── contributing.md             # Contribution guidelines
├── mkdocs.yml                      # MkDocs configuration
├── requirements.txt                # Python dependencies
└── README.md                       # This file
```

## Configuration

The `mkdocs.yml` file contains all configuration including:
- Site name and metadata
- Theme settings (Material for MkDocs)
- Navigation structure
- Markdown extensions
- Plugin settings

## Customization

### Theme Colors
Edit `mkdocs.yml`:
```yaml
theme:
  palette:
    primary: indigo      # Change primary color
    accent: indigo       # Change accent color
```

Available colors: `red`, `pink`, `purple`, `indigo`, `blue`, `cyan`, `teal`, `green`, etc.

### Custom CSS
Add custom styles in `docs/stylesheets/extra.css` and reference in `mkdocs.yml`:
```yaml
extra_css:
  - stylesheets/extra.css
```

### Extensions
Markdown extensions are configured in `mkdocs.yml`. Add more as needed:
- `admonition`: Callout boxes
- `pymdownx.superfences`: Code blocks
- `pymdownx.tabbed`: Tabs
- `pymdownx.emoji`: Emoji support
- `tables`: Table support

## Features

### Material for MkDocs Features Used
- ✅ Instant loading (SPA-like navigation)
- ✅ Sticky tabs navigation
- ✅ Dark/Light theme toggle
- ✅ Search functionality
- ✅ Code copy buttons
- ✅ Syntax highlighting
- ✅ Image lightbox (glightbox)
- ✅ Mobile responsive
- ✅ Social media links

### Content Features
- **Callouts/Admonitions**: `!!! note`, `!!! warning`, `!!! danger`
- **Tabs**: Group related content
- **Code Blocks**: With syntax highlighting and copy button
- **Tables**: Professional looking tables
- **Images**: Responsive with lightbox
- **Diagrams**: Mermaid diagrams (via extensions)
- **Math**: KaTeX/LaTeX equations

## Writing Documentation

### Markdown Examples

**Headings**:
```markdown
# H1 Title
## H2 Subtitle
### H3 Subheading
```

**Callouts**:
```markdown
!!! note "This is a note"
    Note content here

!!! warning "Warning"
    Warning content here

!!! danger "Danger"
    Danger content here

!!! tip "Tip"
    Helpful tip here
```

**Tabs**:
```markdown
=== "Tab 1"
    Content for tab 1

=== "Tab 2"
    Content for tab 2
```

**Code Blocks**:
````markdown
```python
def hello():
    print("Hello, World!")
```
````

**Admonition Types**:
- `note` - General note
- `abstract` - Summary
- `info` - Information
- `tip` - Helpful tip
- `success` - Success message
- `question` - Question
- `warning` - Warning
- `failure` - Failure message
- `danger` - Danger/Critical
- `bug` - Bug report
- `example` - Example
- `quote` - Quote

## Deployment

### GitHub Pages
```bash
# Build and deploy to GitHub Pages
mkdocs gh-deploy
```

### Netlify
1. Connect repository to Netlify
2. Set build command: `mkdocs build`
3. Set publish directory: `site`

### Docker
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["mkdocs", "serve", "-a", "0.0.0.0:8000"]
```

Build and run:
```bash
docker build -t talenthium-docs .
docker run -p 8000:8000 talenthium-docs
```

## Maintenance

### Update Dependencies
```bash
pip install --upgrade -r requirements.txt
```

### Check Documentation
```bash
mkdocs build --strict
```

### Link Checking
```bash
# Install link checker
pip install mkdocs-linkchecker

# Run check
mkdocs build
```

## SEO & Analytics

### Meta Tags
Edit `mkdocs.yml` to add:
```yaml
site_description: Your site description
site_keywords: keyword1, keyword2, keyword3
```

### Google Analytics (Optional)
Install plugin and configure:
```bash
pip install mkdocs-google-analytics
```

## Contributing to Docs

1. Create a new branch
2. Make changes to markdown files
3. Test locally: `mkdocs serve`
4. Submit pull request

### Documentation Standards
- Use clear, concise language
- Include examples and code samples
- Add images where helpful
- Keep documentation up-to-date
- Use consistent formatting
- Link to related pages

## Troubleshooting

### Build Errors
```bash
# Clean build
mkdocs build --clean

# Verbose output
mkdocs build --verbose
```

### Development Server Issues
```bash
# Run on specific port
mkdocs serve -a localhost:8080

# Rebuild on every change
mkdocs serve --watch-theme
```

### Theme Issues
- Clear cache: Delete `site/` directory
- Rebuild: `mkdocs build --clean`
- Check `mkdocs.yml` syntax

## Resources

- **Material for MkDocs**: https://squidfunk.github.io/mkdocs-material/
- **MkDocs**: https://www.mkdocs.org/
- **Markdown Guide**: https://www.markdownguide.org/
- **PyDown Extensions**: https://facelessuser.github.io/pymdown-extensions/

## License

Documentation is part of Talenthium project. See LICENSE file for details.

## Support

For documentation issues or improvements:
- GitHub Issues: [Create an issue](#)
- Email: docs@talenthium.com
- Discussions: [GitHub Discussions](#)

---

**Last Updated**: February 2026
**Status**: Complete ✅
