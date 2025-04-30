# Contributing Guidelines

Thank you for considering contributing to the External Resource Checker! This document outlines the process for contributing to the project and how to get started.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Project Structure](#project-structure)
- [Contributing as a Non-Technical Team Member](#contributing-as-a-non-technical-team-member)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Adding New Detection Features](#adding-new-detection-features)
- [UI Component Guidelines](#ui-component-guidelines)
- [Testing](#testing)
- [Database Schema Updates](#database-schema-updates)
- [Updating Documentation](#updating-documentation)
- [Submitting Pull Requests](#submitting-pull-requests)
- [Reporting Issues](#reporting-issues)

## Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct. Please be respectful, inclusive, and constructive in all interactions.

## Project Structure

The project follows this basic structure:

```
website-analyzer/
├── src/
│   ├── components/
│   │   ├── ui/          # UI components for displaying analysis results
│   │   └── ...          # Higher-level components
│   ├── lib/
│   │   ├── analyzer.js  # Core analysis functionality
│   │   └── ...          # Other utilities
│   ├── context/         # React context providers
│   └── ...
├── public/
└── ...
```

## Contributing as a Non-Technical Team Member

We welcome contributions from team members of all backgrounds and technical skill levels! Here are ways non-technical team members can make valuable contributions:

### Testing and Feedback

1. **User Testing:** Try the tool on different websites and share your experience
2. **UX Feedback:** Provide feedback on the interface, reporting, and overall user experience
3. **Bug Reporting:** Report any issues you encounter using the [Issue Template](https://github.com/kvanrooyen-inv/external-resource-verifier/issues/new)

### Documentation

1. **User Guides:** Help create or improve user-facing documentation
2. **Use Case Examples:** Document real-world examples of how the tool can be used
3. **Copywriting:** Improve error messages, tooltips, and other UI text

### Feature Suggestions

1. **New Checks:** Suggest new web technologies or patterns that the tool should detect
2. **Reporting Improvements:** Provide ideas for better ways to present analysis results
3. **Workflow Enhancements:** Recommend improvements to the overall workflow

### How to Contribute Non-Technical Content

1. For content suggestions, create a new issue with the "content" or "documentation" label
2. For direct text contributions, you can:
   - Edit markdown files directly on GitHub
   - Submit changes via Pull Request
   - Share Google Docs or other formats via issues

Your contributions help make this tool more accessible and user-friendly for everyone!

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm
- Git

### Setup

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```
   git clone https://github.com/YOUR-USERNAME/external-resource-verifier.git
   ```
3. Navigate to the project directory:
   ```
   cd external-resource-verifier
   ```
4. Install dependencies:
   ```
   npm install
   ```
5. Start the development server:
   ```
   npx netlify dev
   ```

This is used (as opposed to `npm run dev`) so that the Netlify functions work as intended

## Development Workflow

1. Create a new branch for your feature or fix:
   ```
   git checkout -b feature/your-feature-name
   ```
   or
   ```
   git checkout -b fix/issue-you-are-fixing
   ```

2. Make your changes, following the project's coding standards

3. Commit your changes with descriptive commit messages:
   ```
   git commit -m "Add feature: description of your changes"
   ```

4. Push to your fork:
   ```
   git push origin feature/your-feature-name
   ```

5. Submit a pull request to the main repository

## Adding New Detection Features

The ERC can detect various web technologies and features. To add a new detection feature:

1. Open `src/lib/analyzer.js`
2. Add a new detection function (follow existing patterns)
3. Export your function and add it to the `analyzeWebsite` function
4. Create a corresponding UI component in `src/components/ui/`
5. Update `ResultsContainer.js` to include your new component

### Example: Adding a New Detection Feature

```javascript
// In analyzer.js
export const detectNewFeature = (html) => {
  // Your detection logic here
  const detectedItems = [];
  
  // Process HTML and find features
  
  return detectedItems;
};

// Update analyzeWebsite function to include your feature
export const analyzeWebsite = (html, libraryRules) => {
  // ...existing code
  const detectedNewFeature = detectNewFeature(html);
  
  return {
    // ...existing properties
    detectedNewFeature,
  };
};
```

Then create a UI component:

```jsx
// In src/components/ui/NewFeatureCard.js
import React, { useState } from "react";
import { FiChevronDown, FiChevronRight } from "react-icons/fi";

const NewFeatureCard = ({ newFeatureItems }) => {
  const [expanded, setExpanded] = useState(false);
  
  return (
    <div className="bg-[#e6e7ed] dark:bg-[#414868] rounded-lg overflow-hidden">
      {/* Header */}
      <div
        className="flex items-center justify-between px-4 py-3 cursor-pointer"
        onClick={() => setExpanded(!expanded)}
      >
        {/* Component content */}
      </div>
      
      {/* Expanded content */}
      {expanded && (
        // Display results
      )}
    </div>
  );
};

export default NewFeatureCard;
```

Finally, update the ResultsContainer:

```jsx
// In ResultsContainer.js
import NewFeatureCard from "./NewFeatureCard";

const ResultsContainer = ({
  // ...existing props
  newFeatureItems,
}) => {
  const hasResults =
    // ...existing checks
    newFeatureItems.length > 0;
    
  // Add your component to the render
  return (
    <div className="space-y-4">
      {/* ...existing components */}
      
      {newFeatureItems && newFeatureItems.length > 0 && (
        <NewFeatureCard newFeatureItems={newFeatureItems} />
      )}
    </div>
  );
};
```

## UI Component Guidelines

When creating UI components, follow these guidelines:

1. Use the existing color scheme and design patterns:
   - Light theme: Background `#e6e7ed`, Text `#343b58`
   - Dark theme: Background `#414868`, Text `#e6e7ed`

2. Components should be collapsible/expandable for better UX

3. Each card should include:
   - A header with an icon and count
   - Expandable details section
   - Syntax highlighting for code snippets when applicable

4. Use the existing component structure as a template

5. Always support both light and dark themes

## Testing

> **Proper testing coming soon. See [#72](https://github.com/kvanrooyen-inv/external-resource-verifier/issues/72) for more details and development.**

![](https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExaXd2ZzN4cWJmdTU4dHhveGZtcHBod3JheG40YnF1N2NqM3plOTd3ayZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/4JEGvm7EV3KOsYNAvZ/giphy.gif)

## Database Schema Updates

When adding new detection features that require database updates, please note that Supabase schema changes need to be coordinated with the project maintainer.

### Supabase Integration Process

1. **Notify the Maintainer**: When adding new detection features, create an issue tagged with "database" to notify the maintainer that schema changes will be required

2. **Required Information**:
   - Name of the new detection feature
   - Data structure (types, format)
   - Example of the data to be stored
   - Any relationships to existing data

3. **Schema Updates**: The project maintainer will:
   - Update the Supabase schema
   - Update the save-report.js function to include the new data fields
   - Provide confirmation when the changes are ready

4. **Current Schema**:
   The current schema includes these fields for detection features:
   ```
   - detected_libraries: array
   - detected_alerts: array
   - detected_lazy_loading: array
   - detected_form_validation: array (of form objects)
   - detected_aria_attributes: array
   - detected_meta_tags: array
   - detected_semantic_elements: array
   - detected_grid_flexbox: array
   ```

5. **Testing New Features**: Once the schema is updated, we recommend:
   - Testing with the development environment first
   - Verifying data is correctly saved and retrieved
   - Checking the results display correctly in the UI

Never modify the database schema or functions yourself - always coordinate with the maintainer to ensure proper integration.

## Updating Documentation

When adding new features or making significant changes:

1. Update relevant documentation in code comments
2. Update the README.md if necessary
3. Consider adding examples to showcase the feature

## Submitting Pull Requests

1. Make sure your code follows the project's style and passes all tests
2. Update documentation as needed
3. Provide a clear description of your changes in the PR
4. Link to any related issues
5. Be responsive to feedback and questions

## Reporting Issues

When reporting issues, please include:

1. A clear description of the problem
2. Steps to reproduce the issue
3. Expected vs. actual behavior
4. Browser/environment information
5. Screenshots if applicable

---

Thank you for contributing to the External Resource Checker! Your efforts help make this tool better for everyone.