# CLAUDE.md - AI Video Generator Pro

## Project Overview

**AI Video Generator Pro** is a Streamlit-based web application that generates viral video content for social media platforms. The application creates pre-written scripts, custom thumbnails, and data visualization charts optimized for vertical video formats (YouTube Shorts, TikTok, Instagram Reels).

**Language**: French (Interface and content)
**Format**: 9:16 vertical video (1080x1920px)
**Target Platforms**: YouTube Shorts, TikTok, Instagram Reels

## Repository Structure

```
/home/user/video/
├── app-pure.py          # Main application file (632 lines)
├── requirements.txt     # Python dependencies
└── .git/               # Git repository
```

### Architecture Pattern

This is a **single-file Streamlit application** with a monolithic architecture:
- No external APIs or databases
- All logic contained in one Python file
- Self-contained with embedded data (scripts, styling)
- Stateless design (no persistent storage)

## Core Components

### 1. Pre-written Viral Scripts (`VIRAL_SCRIPTS` dictionary)

Location: `app-pure.py:40-98`

Four predefined viral script topics in French:
- **emploi**: AI impact on employment (40% job loss by 2030)
- **politique**: AI manipulation in politics (election targeting)
- **crypto**: MiCA regulation in Europe
- **ia_general**: General AI revolution overview

**Format**: Each script is ~200-250 words, designed for 60-second videos with:
- Hook in first 8 seconds
- Shocking statistics
- Urgent tone
- Call-to-action for engagement

### 2. Thumbnail Generation (`create_viral_thumbnail` function)

Location: `app-pure.py:100-202`

**Functionality**:
- Creates 1080x1920px images using PIL (Pillow)
- Three style presets: `urgent`, `expert`, `breaking`
- Dynamic color schemes per style
- Text elements: main word, subtitle, badge, emojis
- Font fallback for Streamlit Cloud compatibility

**Style Color Schemes**:
```python
urgent:   bg=#FF4444, text=#FFFFFF, accent=#FFFF00
expert:   bg=#2E86AB, text=#FFFFFF, accent=#00FFFF
breaking: bg=#FF6B35, text=#000000, accent=#FFFF00
```

### 3. HTML/CSS Charts (`create_html_chart` function)

Location: `app-pure.py:204-298`

Generates pure HTML/CSS visualizations (no JavaScript dependencies):
- **Employment chart**: Bar chart showing 60% protected vs 40% threatened jobs
- **Politics chart**: Multi-bar chart of AI manipulation effectiveness
- **Investment chart**: Line chart showing AI investment growth 2020-2024

**Why HTML/CSS**: Avoids heavy dependencies (matplotlib, plotly) for faster deployment on Streamlit Cloud.

### 4. Main UI (`main` function)

Location: `app-pure.py:300-631`

**Layout**: Two-column design
- **Left column (3/5 width)**: Content generation interface
  - Topic selection dropdown
  - Style selection dropdown
  - Advanced customization options
  - Generation button
  - Results display (script, thumbnail, chart)

- **Right column (2/5 width)**: Analytics and guidance
  - Live stats (simulated)
  - Trending topics
  - Viral formula guide
  - Viral keywords
  - Upcoming features
  - Support section

## Development Workflows

### Adding a New Viral Script Topic

1. **Add to `VIRAL_SCRIPTS` dictionary** (app-pure.py:40)
   ```python
   VIRAL_SCRIPTS = {
       "new_topic": """Your script content here..."""
   }
   ```

2. **Update topic selector** (app-pure.py:324-333)
   ```python
   topic_choice = st.selectbox(
       "💡 Choisissez votre sujet viral",
       ["ia_general", "emploi", "politique", "crypto", "new_topic"],
       format_func=lambda x: {
           # ... existing topics ...
           "new_topic": "🆕 Your Topic Display Name"
       }[x]
   )
   ```

3. **Add corresponding chart** (app-pure.py:204-298)
   - Create new HTML/CSS chart in `create_html_chart()`
   - Use conditional logic based on topic name

### Modifying Thumbnail Styles

**Location**: `app-pure.py:100-202`

To add a new style:
1. Add color scheme in conditional block (lines 105-116)
2. Add subtitle text in `subtitles` dict (lines 156-160)
3. Add badge text in `badge_texts` dict (lines 178-182)
4. Update style selector dropdown (lines 336-344)

### Customizing UI Components

**CSS Styling**: Located at app-pure.py:14-37
- Modify `.big-title`, `.success-zone`, `.metric-box` classes
- Uses inline `st.markdown()` with `unsafe_allow_html=True`

**Color Scheme**:
- Primary: `#FF6B35` (orange)
- Secondary: `#3B82F6` (blue)
- Success: `#10B981` (green)
- Warning: `#F59E0B` (amber)

## Key Conventions for AI Assistants

### Code Style

1. **French Comments and Strings**: All user-facing text is in French
   ```python
   # Configuration basique
   st.header("🚀 Génération de Contenu Viral")
   ```

2. **Emoji Usage**: Heavy use of emojis for engagement
   - Section headers: 🚀, 🎬, 💡, 📊, etc.
   - User feedback: ✅, ⚠️, 🔥, etc.

3. **Inline Styling**: Extensive use of HTML/CSS within Python
   ```python
   st.markdown("""<div style="...">content</div>""", unsafe_allow_html=True)
   ```

4. **No External Dependencies**: Keep dependencies minimal
   - Avoid matplotlib, plotly, pandas, numpy
   - Use PIL for images, pure HTML/CSS for charts

### Naming Conventions

- **Functions**: `snake_case` (e.g., `create_viral_thumbnail`, `create_html_chart`)
- **Variables**: `snake_case` (e.g., `topic_choice`, `custom_title`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `VIRAL_SCRIPTS`)
- **Streamlit columns**: Descriptive prefixes (e.g., `col1`, `col_m1`, `col_stat1`)

### Performance Considerations

1. **Simulated Progress**: Uses `time.sleep()` for UX perception (lines 363-389)
2. **Random Stats**: Uses `random.randint()` for "live" metrics (lines 505-517)
3. **Font Fallback**: Try-except for font loading to support Streamlit Cloud (lines 123-131)
4. **Image Format**: PNG with quality=95 for downloads (line 437)

### Testing Considerations

**No automated tests exist**. When adding features:

1. **Manual Testing Checklist**:
   - Test all topic selections
   - Test all style combinations
   - Verify thumbnail download works
   - Check script copy functionality
   - Test on different screen sizes
   - Verify Streamlit Cloud compatibility

2. **Font Testing**: Always test with font fallback
   ```python
   try:
       font = ImageFont.truetype("arial.ttf", 140)
   except:
       font = ImageFont.load_default()
   ```

3. **Browser Compatibility**: Test clipboard functionality
   - JavaScript `navigator.clipboard.writeText()` may not work in all browsers

## Deployment

### Streamlit Cloud

**Current deployment target**: Streamlit Cloud

**Requirements**:
- Python 3.8+
- streamlit==1.25.0
- Pillow==9.3.0

**Configuration**:
- No `.streamlit/config.toml` needed (deleted in commit 8e7c61d)
- Uses default Streamlit Cloud settings
- No secrets or environment variables required

**Entry Point**: `streamlit run app-pure.py`

### Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run application
streamlit run app-pure.py

# Access at http://localhost:8501
```

## Git Workflow

### Branch Strategy

- **Main branch**: Not specified in current state
- **Feature branches**: Use `claude/` prefix followed by session ID
- Example: `claude/claude-md-mit0rasgmjouu94v-01Y5zNd629vf1HbhB6ceB3SJ`

### Commit History Pattern

Recent commits show iterative refinement:
```
8e7c61d Delete .streamlit directory
cb9fd09 app-pure.py
71b89cf requirements.txt
49e4359 app-ultra-minimal.py
a3089b3 requirements.txt
```

**Commit Message Style**: Brief, descriptive (file names or actions)

### Making Changes

1. Work on `claude/` prefixed branch
2. Commit with clear messages
3. Push with `-u origin <branch-name>`
4. Retry up to 4 times with exponential backoff on network errors

## Common Tasks

### Task 1: Add New Viral Topic

**Files to modify**: `app-pure.py`

**Steps**:
1. Add script to `VIRAL_SCRIPTS` dict (line 40)
2. Update topic selector (line 324)
3. Add chart HTML in `create_html_chart()` (line 204)
4. Test all three styles with new topic

### Task 2: Modify Thumbnail Design

**Files to modify**: `app-pure.py`

**Steps**:
1. Locate `create_viral_thumbnail()` function (line 100)
2. Modify layout dimensions or text positioning
3. Update color schemes if needed (lines 105-116)
4. Test PNG export and download

### Task 3: Add New Style Preset

**Files to modify**: `app-pure.py`

**Steps**:
1. Add color scheme in thumbnail function (line 105)
2. Add subtitle in `subtitles` dict (line 156)
3. Add badge in `badge_texts` dict (line 178)
4. Update style selector options (line 336)
5. Test thumbnail generation with new style

### Task 4: Optimize for Different Platform

**Current**: 9:16 format (1080x1920)

**To support 16:9 (YouTube horizontal)**:
1. Add format selector to UI
2. Modify dimensions in `create_viral_thumbnail()` (line 102)
3. Adjust text positioning for landscape
4. Update info messages about platform compatibility

## Troubleshooting

### Common Issues

1. **Font not loading on Streamlit Cloud**
   - Already handled with try-except fallback (lines 123-131)
   - Uses default font when TrueType fails

2. **Image too large for download**
   - Current: 1080x1920 PNG with quality=95
   - Solution: Reduce quality parameter or resize image

3. **Clipboard copy not working**
   - JavaScript clipboard API requires HTTPS
   - May not work in all browsers
   - Provide fallback: manual copy from text area

4. **Slow generation**
   - Artificial delays for UX (lines 363-389)
   - Can remove `time.sleep()` calls if needed

5. **Chart not displaying**
   - Check HTML/CSS syntax in `create_html_chart()`
   - Verify `unsafe_allow_html=True` is set
   - Test in different browsers

## Dependencies

### Core Dependencies

```
streamlit==1.25.0  # Web application framework
Pillow==9.3.0      # Image processing (PIL)
```

### Why So Minimal?

- **Fast deployment**: Streamlit Cloud deployment under 1 minute
- **No heavy computation**: Pre-written scripts, simple image generation
- **No data science**: Pure HTML/CSS charts instead of matplotlib/plotly
- **Reliability**: Fewer dependencies = fewer breaking changes

### When to Add Dependencies

Only add if absolutely necessary:
- ❌ Don't add: matplotlib, plotly, pandas, numpy (overkill for this app)
- ❌ Don't add: database libraries (no persistence needed)
- ❌ Don't add: API clients (no external services)
- ✅ Consider: Font libraries if custom fonts are critical
- ✅ Consider: Image manipulation libraries for advanced effects

## Future Features (Planned)

From app-pure.py:577-601, planned features include:

1. **TTS Integration** (Week 1): Direct AI voice generation
2. **Talking Avatar** (Week 2): Lip-sync video generation
3. **AI Visuals** (Week 3): Custom image generation
4. **Auto-Upload** (Month 1): YouTube API integration
5. **ChatBot** (Month 2): Personalized recommendations

### Implementation Considerations

When adding these features:
- Keep deployment simple (Streamlit Cloud compatible)
- Minimize dependencies where possible
- Consider API rate limits and costs
- Maintain French language interface
- Preserve existing functionality

## Security Considerations

### Current Security Posture

- **No user authentication**: Public access
- **No data storage**: No PII collected
- **No external API calls**: Self-contained
- **Input validation**: Limited (Streamlit handles most)

### Potential Vulnerabilities

1. **XSS via custom title input**
   - Current: Limited risk (text displayed in PIL image)
   - Mitigation: Already sanitized in JavaScript escape (line 420)

2. **HTML injection in markdown**
   - Current: All HTML is hardcoded, not user-provided
   - Risk: Low (no user HTML input accepted)

3. **Resource exhaustion**
   - Current: Single thumbnail generation per request
   - Risk: Low (fast generation ~1 second)

### Recommendations

If adding user uploads or external APIs:
- Validate all inputs
- Sanitize file uploads
- Rate limit API calls
- Add CSRF protection
- Implement authentication for sensitive features

## Performance Metrics

### Current Performance

- **Generation time**: ~1 second (actual) + ~1 second (simulated delay)
- **Thumbnail size**: ~200-500KB PNG
- **Script length**: 200-250 words
- **Page load**: < 2 seconds on Streamlit Cloud

### Optimization Opportunities

1. **Remove artificial delays**: Lines 363-389 have `time.sleep()`
2. **Compress images**: Reduce quality from 95 to 85
3. **Lazy load charts**: Only generate when topic selected
4. **Cache functions**: Use `@st.cache_data` for static content

## Accessibility

### Current State

- ❌ No ARIA labels
- ❌ No keyboard navigation
- ❌ No screen reader support
- ✅ High contrast colors (good visibility)
- ✅ Clear visual hierarchy
- ⚠️ Heavy emoji use (may confuse screen readers)

### Improvements for Accessibility

1. Add alt text for generated images
2. Provide text alternatives for emojis
3. Ensure sufficient color contrast ratios
4. Test with screen readers
5. Add keyboard shortcuts for main actions

## Localization

### Current Language

**French only** - All text hardcoded in French

### Adding English Support

If internationalization needed:

1. Extract all strings to language dict
   ```python
   STRINGS = {
       "fr": {"title": "AI Video Generator Pro", ...},
       "en": {"title": "AI Video Generator Pro", ...}
   }
   ```

2. Add language selector in UI
3. Update all `st.markdown()` and string literals
4. Translate viral scripts
5. Localize date/number formatting

## Contributing Guidelines

### For AI Assistants Working on This Codebase

1. **Always maintain French language** in user-facing text
2. **Keep dependencies minimal** - justify any additions
3. **Test on Streamlit Cloud** - ensure deployment compatibility
4. **Preserve existing functionality** - don't break working features
5. **Document changes** - update this CLAUDE.md file
6. **Follow existing patterns** - maintain code style consistency
7. **Consider mobile users** - test responsive layout
8. **Optimize for speed** - keep generation under 2 seconds

### Code Review Checklist

Before committing changes:

- [ ] All French text is grammatically correct
- [ ] Emojis are used appropriately
- [ ] No new heavy dependencies added
- [ ] Thumbnail generation still works
- [ ] Script copy functionality tested
- [ ] Download button works
- [ ] Charts render correctly
- [ ] Mobile layout not broken
- [ ] No console errors in browser
- [ ] Streamlit Cloud compatible

## Resources

### Streamlit Documentation

- Main docs: https://docs.streamlit.io/
- Layout: https://docs.streamlit.io/library/api-reference/layout
- Components: https://docs.streamlit.io/library/api-reference/widgets

### PIL/Pillow Documentation

- Docs: https://pillow.readthedocs.io/
- ImageDraw: https://pillow.readthedocs.io/en/stable/reference/ImageDraw.html
- ImageFont: https://pillow.readthedocs.io/en/stable/reference/ImageFont.html

### Viral Content Best Practices

App implements these principles:
- Hook in first 3-8 seconds
- Shocking statistics for engagement
- Urgent/pressing tone
- Clear call-to-action
- Visual impact with bold colors
- Optimized for mobile viewing (9:16)

## Changelog

### Version History

Based on git commits:

- **8e7c61d**: Removed `.streamlit` directory (simplified deployment)
- **cb9fd09**: Main application file (`app-pure.py`)
- **71b89cf**: Updated `requirements.txt` to minimal versions
- **49e4359**: Previous version (`app-ultra-minimal.py`)

### Current State (2025-12-05)

- Single-file application (`app-pure.py`)
- Minimal dependencies (streamlit + Pillow)
- Four viral topics with pre-written scripts
- Three thumbnail style presets
- HTML/CSS charts for data visualization
- French language interface
- Streamlit Cloud ready

---

**Last Updated**: 2025-12-05
**Branch**: `claude/claude-md-mit0rasgmjouu94v-01Y5zNd629vf1HbhB6ceB3SJ`
**Maintainer**: AI Assistant
**Status**: Active Development
