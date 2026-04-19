# Adventure Runner - Policy Pages

Legal and compliance documentation for the Adventure Runner Discord bot, hosted on GitHub Pages.

## 📋 Documents

- **[Terms of Service](./terms.html)** - Usage terms, liability limits, dispute resolution
- **[Privacy Policy](./privacy.html)** - Data collection, retention, GDPR/CCPA compliance
- **[Terms PDF](./terms.pdf)** - Downloadable PDF version of Terms of Service

## 🔍 Compliance

These pages comply with:
- ✅ **WCAG 2.1 AA** - Web Content Accessibility Guidelines
- ✅ **GDPR** - General Data Protection Regulation (EU)
- ✅ **CCPA/CPRA** - California Consumer Privacy Act
- ✅ **ADA** - Americans with Disabilities Act
- ✅ **Section 508** - Federal accessibility requirements
- ✅ **COPPA** - Children's Online Privacy Protection Act

## 🚀 Deployment

Pages are automatically deployed to GitHub Pages on push to `main` branch via GitHub Actions.

**GitHub Pages URL**: `https://goblincoders.github.io/adventure_runner/`

### Workflow Details
- **Trigger**: Push to `main` branch (or manual workflow dispatch)
- **Build**: Artifact upload via `actions/upload-pages-artifact@v3`
- **Deploy**: Automatic deployment via `actions/deploy-pages@v4`
- **Permissions**: Pages write access with OIDC token

## 🔗 Key Files

```
.github/workflows/deploy.yml     # GitHub Pages deployment workflow
index.html                        # Landing page with links
terms.html                        # Terms of Service (12KB, self-contained CSS)
privacy.html                      # Privacy Policy (12KB, self-contained CSS)
terms.pdf                         # PDF version of Terms
terms.txt                         # Plain text version for accessibility
.nojekyll                         # Disable Jekyll processing for proper file serving
```

## 🎨 Features

- **Modern Design**: Dark gradient theme (purple/blue), high contrast
- **Fully Responsive**: Mobile, tablet, and desktop optimized
- **Accessibility**: 
  - Skip-to-content links
  - Proper semantic HTML with ARIA labels
  - High color contrast (16:1+)
  - Keyboard navigation support
  - Focus indicators
  - Alternative text formats
- **Self-Contained**: All CSS embedded (no external dependencies)
- **Fast Loading**: ~12KB per HTML file, no web fonts

## 📝 Contact

For legal inquiries or data requests:
- **Email**: data@goblincoders.com
- **Data Protection Officer**: DPO available in Privacy Policy

## ⚖️ Legal Notice

These policies apply to the Adventure Runner Discord bot. The bot tracks:
- Discord user IDs (for player account tracking)
- In-game location and adventure progress
- Purchase history and spending

By using the bot, you agree to these terms and policies.

## 🛠️ Development

### Local Testing

```bash
# Start local server
python3 -m http.server 8000

# Visit pages
# http://localhost:8000/
# http://localhost:8000/terms.html
# http://localhost:8000/privacy.html
```

### Accessibility Auditing

```bash
# Install tools (if not in CI)
npm install -g pa11y lighthouse @axe-core/cli

# Run audits
pa11y http://localhost:8000/terms.html
lighthouse http://localhost:8000/terms.html --output=json
npx @axe-core/cli http://localhost:8000/terms.html
```

## 📄 License

These policy documents are proprietary to Goblin Coders. Use for reference only.

---

**Last Updated**: April 19, 2026  
**Version**: 1.0
