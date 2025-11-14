# Commons AI Website - Technical Specification

## Overview
A minimalistic, single-page website for Commons AI consulting company. The site prioritizes clarity, simplicity, and fast load times with a focus on content over graphics.

## Technical Stack
- **Frontend**: HTML5, Tailwind CSS
- **Deployment**: Vercel
- **Build Tool**: Tailwind CSS CLI or CDN
- **Responsive Framework**: Tailwind CSS (built-in responsive design)

## Design Principles
- Minimalistic design inspired by Thinking Machines Lab (thinkingmachines.ai) [[thinkingmachines.ai_.png]]
- Generous white space
- Clean typography
- No graphics or imagery
- Professional yet approachable tone
- Mobile-first responsive design

## Page Structure

### 1. Header
- Company name: "Commons AI"
- Simple, clean logo/wordmark
- Fixed or static position (to be determined during implementation)

### 2. Hero Section
- Clear value proposition
- One-sentence explanation of what Commons AI does
- Target: 10-second comprehension time
- **Content**: Explanation of generative AI workshops and consulting services for Georgian businesses, government, and educational institutions

### 3. What We Offer Section
**Two main service offerings:**
- **Workshops**: Generative AI workshops
- **Consulting**: AI consulting services

Each offering should have:
- Brief description (2-3 sentences max)
- Target audience mention

### 4. About Section
**Three co-founders to feature:**
1. Me (name and role to be provided)
2. Tato (name and role to be provided)
3. Sandro (name and role to be provided)

Each founder profile should include:
- Name
- Brief expertise description (1-2 sentences)
- Role/specialization

**Note**: This section provides credibility in absence of client testimonials

### 5. Contact Section
**Two options** (choose during implementation):
- Option A: Email address display with mailto link

## Content Requirements
- **Total word count**: 200-400 words across entire page
- **Tone**: Professional but approachable
- **Language**: English (with consideration for Georgian audience)
- **Copy focus**: Clarity over creativity

## Technical Requirements

### Responsiveness
- Mobile breakpoint: 768px and below
- Tablet breakpoint: 769px - 1024px
- Desktop: 1025px and above
- Touch-friendly elements on mobile (min 44px touch targets)

### Typography
- System font stack for fast loading
- Clear hierarchy (H1, H2, body text)
- Readable font sizes (minimum 16px body text on mobile)
- Adequate line height for readability (1.5-1.6)

### Layout
- Single column on mobile
- Appropriate margins and padding for white space
- Centered content with max-width container (e.g., 1200px)
- Section spacing for visual breathing room

### Performance
- Target: < 1 second load time
- Optimized Tailwind CSS with PurgeCSS to remove unused styles
- No JavaScript required unless for contact form validation
- Optimized for Lighthouse score > 90

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge - last 2 versions)
- Graceful degradation for older browsers

## File Structure
```
commons-ai/
├── index.html
├── tailwind.config.js (if using CLI)
├── package.json (if using CLI)
└── vercel.json (if needed for deployment config)
```

**Note**: Uses Tailwind CSS CDN for simplicity, or CLI with build process if optimization is needed.

## Deployment
- **Platform**: Vercel
- **Domain**: TBD
- **CI/CD**: Automatic deployment on git push to main branch
- **Environment**: Production only (no staging required initially)

## Future Considerations (Out of Scope for v1)
- Client testimonials section
- Case studies
- Blog/resources section
- Multi-language support (Georgian/English toggle)
- Newsletter signup

## Success Metrics
- Visitor can understand what Commons AI does within 10 seconds
- Contact form/email is easily accessible
- Site loads in under 1 second
- Mobile experience is seamless
- Professional impression that builds trust

## Open Questions
1. Exact names and bios for the three founders: use mock data
2. Specific email address for contact: info@commons-ai.com
3. Custom domain name : commons-ai.com


## About us:
Tato Khundadze
Shota Azikuri
Alexander Tsagareli
