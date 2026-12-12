# Contributing to ElectroSheet PRO

Thank you for considering a contribution to **ElectroSheet PRO**!

ElectroSheet PRO is an educational, interactive electronics reference for engineers, repair technicians, and students. It covers component data, interactive pinouts, testing references, troubleshooting, comparisons, and learning activities.

We welcome contributions from software developers, electronics engineers, technicians, students, and technical educators.

## Ways to contribute

- Report reproducible bugs.
- Propose improvements or new features.
- Add or correct electronic component records.
- Improve pinout diagrams, package information, and technical explanations.
- Improve accessibility, responsive behavior, and user experience.
- Improve Arabic RTL presentation or English documentation.
- Improve performance, maintainability, and browser compatibility.

## Before you start

1. Search existing Issues and Pull Requests to avoid duplicate work.
2. For a significant change, open a Feature Request or start a Discussion before implementing it.
3. Do not include API keys, passwords, private data, or other secrets in commits or Issues.
4. For security vulnerabilities, follow `SECURITY.md`; do not publish exploit details in a public Issue.

## Project-specific contribution guidance

### Application code

The current application is primarily a static web application using HTML5, CSS3, and vanilla JavaScript. Please:

- Follow the existing coding style and keep changes focused.
- Preserve the existing responsive layout and Arabic right-to-left (RTL) experience.
- Check both Arabic and English content where a change affects shared UI.
- Avoid adding a framework or large dependency without first discussing the proposal.
- Keep browser compatibility and GitHub Pages deployment in mind.
- Do not commit generated files, temporary files, or unrelated formatting changes.

### Component database

When adding or editing a component:

- Use the existing data structure and naming conventions in `parts-database.json`.
- Provide the exact manufacturer part number where possible.
- Verify pin numbering, package type, polarity, and electrical ratings against a reliable manufacturer datasheet.
- Clearly distinguish typical values from maximum ratings.
- Include units with numeric values and avoid unsupported assumptions.
- Cite or link the manufacturer datasheet in the record or supporting documentation when possible.
- Check for duplicates and ensure the component can be found through the application's search and filters.
- Do not present uncertain measurements or generic test values as universal specifications.

### Electrical safety and technical accuracy

- Testing instructions must clearly identify whether a circuit should be powered or disconnected.
- Include appropriate warnings for stored energy, capacitors, mains-powered equipment, and other hazardous conditions.
- Never recommend bypassing protective devices or safety interlocks.
- State when a procedure requires qualified supervision or specialist equipment.
- Do not treat example readings as guaranteed values for every circuit.

## Development workflow

1. Fork this repository.
2. Clone your fork.
3. Create a focused branch.
4. Make your changes.
5. Test the affected features in a browser.
6. Review your diff for accidental changes and secrets.
7. Commit and push your branch.
8. Open a Pull Request against the repository's default branch.

Example commands:

```bash
git clone https://github.com/YOUR-USERNAME/Electro-sheet-PRO.git
cd Electro-sheet-PRO
git checkout -b feature/short-description

# Make and test your changes

git add .
git commit -m "Add: describe the change"
git push origin feature/short-description
```

Then open a Pull Request on GitHub.

## Testing checklist

Before submitting, check the items relevant to your change:

- [ ] The application loads without new console errors.
- [ ] Search and category filters still work.
- [ ] Component details and pinout interactions work.
- [ ] Arabic RTL layout remains readable.
- [ ] English content remains readable where applicable.
- [ ] Dark and light themes remain usable.
- [ ] The layout works on mobile and desktop.
- [ ] PWA-related behavior has not been unintentionally broken.
- [ ] New component data has been checked against a reliable datasheet.
- [ ] No secrets, personal data, or unrelated files were committed.

If a checklist item does not apply, explain why in the Pull Request.

## Commit messages

Use short, descriptive commit messages. Suggested prefixes:

- `Add:` new feature or component data
- `Fix:` bug fix
- `Docs:` documentation changes
- `UI:` interface or styling changes
- `Refactor:` code restructuring without intended behavior changes
- `Data:` component database updates

## Pull Requests

A good Pull Request should:

- Explain the problem and the proposed solution.
- Link related Issues using GitHub keywords where appropriate (for example, `Fixes #12`).
- Include screenshots for visible UI changes.
- Describe how the change was tested.
- Identify any technical data source used.
- Keep one logical change per Pull Request where practical.

The maintainer may ask for revisions before merging.

## Questions

For general help, see `SUPPORT.md`. For security concerns, see `SECURITY.md`.

Thank you for helping improve ElectroSheet PRO!
