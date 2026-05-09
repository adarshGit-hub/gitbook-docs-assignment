# Navigation Guidelines

Creating a clear navigation structure is essential for user experience. GitBook provides several ways to organize content.

## Sidebar Best Practices
The left-hand sidebar should follow a logical flow:
1. **Introduction**: Start with a high-level overview.
2. **Getting Started**: Steps for new users.
3. **Deep Dives**: Detailed technical documentation.
4. **Appendices**: Reference material.

## Nested Navigation
Nesting allows you to group sub-topics under a main topic. In `SUMMARY.md`, this is achieved using indentation.

### Example
```markdown
* [Parent Topic](parent.md)
  * [Sub Topic A](sub-a.md)
  * [Sub Topic B](sub-b.md)
```

## Right-Side Sub-Navigation
GitBook automatically generates a "Table of Contents" on the right side of the page based on the headings within that page.

### How to Trigger it
Use `##` and `###` tags to define sub-headers. These will appear as clickable anchor links on the right.
