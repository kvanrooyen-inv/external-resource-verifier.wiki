# Features & Capabilities

This document outlines the core features and detection capabilities of the **External Resource Checker** (shortened to ERC). The tool scans a webpage's HTML content and identifies various components, libraries, and web development practices.

## Core Features

External Resource Checker examines a URL and extracts information about the website's technical implementation, including:

- **Library Detection**: Identifies JavaScript libraries and frameworks used on the page
- **Accessibility Features**: Detects ARIA labels and attributes
- **Performance Optimizations**: Identifies lazy loading implementations
- **SEO Elements**: Analyzes metadata and favicon implementations
- **Form Validation**: Detects both HTML5 and custom form validation methods
- **Modern Layout Techniques**: Identifies CSS Grid and Flexbox usage
- **Semantic HTML**: Detects proper use of semantic HTML5 elements

## Detection Capabilities

### 1. JavaScript Libraries

The tool can detect the presence of various JavaScript libraries based on specific keywords. Results include:
- Library name
- Number of instances found
- Code lines containing library references

### 2. JavaScript Alerts

Identifies JavaScript `alert()` calls that might affect user experience, providing:
- Alert content
- Line number where the alert occurs

### 3. Accessibility (ARIA) Implementation

Detects ARIA attributes for accessibility compliance:
- Common attributes: `aria-label`, `aria-labelledby`, `aria-describedby`, etc.
- Role attributes for semantic meaning
- Information about which HTML elements contain these attributes

### 4. Lazy Loading

Identifies three types of lazy loading implementations:
- Native HTML `loading="lazy"` attribute usage
- Custom data-src attribute technique
- IntersectionObserver API implementation

### 5. Favicon Detection

Checks for proper favicon implementation:
- Standard favicon links
- Reference URLs
- Line numbers where favicon code appears

### 6. Form Validation

Analyzes form validation methods:
- HTML5 built-in validation (required, pattern, min/max, etc.)
- Custom JavaScript validation
- Detection of validation bypass (novalidate attribute)

### 7. Meta Tags

Comprehensive meta tag analysis categorized by purpose:
- SEO-related meta tags (description, keywords)
- Viewport settings
- Character encoding
- Open Graph (og:) tags for social media sharing
- Twitter Card tags
- Robots directives

### 8. Semantic HTML Elements

Identifies proper usage of semantic HTML5 elements, including:
- `article`, `section`, `nav`, `header`, `footer`
- `aside`, `details`, `figure`, `figcaption`
- `main`, `mark`, `summary`, `time`
- `address`, `progress`, `meter`, etc.

### 9. Modern CSS Layout Techniques

Detects CSS Grid and Flexbox implementations:
- Inline styles using grid/flexbox
- Internal CSS rules for layout
- Class-based implementations that likely use grid/flexbox
- Combined usage of both technologies

## Technical Details

For each detection category, the ERC provides:
- Element identification
- Line numbers in the source code
- Relevant attributes or content
- Type categorization for easy filtering

---

The *External Resource Checker is designed to provide insights into webpage implementation without the need to manually inspect source code.*