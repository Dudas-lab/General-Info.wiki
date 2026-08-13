**Writing code:**
* Follow language-specific style (Bash, Python, R):
  * Naming convention:
    * Unambiguous and meaningful names (`sequence_id` instead of `id`, `line_count`, `pairwise_aln` instead of `var1` or `p1`, etc.)
    * Cases:
      * `snake_case` for functions, rules and variables
      * `PascalCase` for classes
      * `UPPER_SNAKE_CASE` for constants and environment variables
      * `kebab-case` for directory and file names.

* Keep functions focused on a single responsibility
* Write short but descriptive commit messages.
* Commit as often as possible - even if the code is not completely functional - in order to avoid losing any progress.
* The source code for each lab project must be hosted in a separate GitHub repository under the Dudas' lab organization.
* Single point of truth - avoid recurring code snippets; use functions.
* Development culture:
  * Create issues for reporting bugs and functionality requests
  * Create branches and merge requests instead of editing the main branch.
  * Check if the code works before pushing to main
  * Create tests to ensure functionality is intact

**Code documentation:**
* Comments:
  * A description, usage, and purpose at the top of the file
  * Define code functions
  * Inline comments should explain:
    * Complex algorithms/ loops/ complex logic
    * Known limitations or risks, and also possible workarounds (if any)
* Wiki - Documentation must be clear, accurate, and kept up to date with code and version change details.
* All public classes, modules, services, and libraries shall include:
  * Purpose
  * Key responsibilities
  * Usage considerations
  * Dependencies, requirements, and Environments  shall be explicitly defined
    * Requirements.txt
    * OS
    *  Environment.yml
    * Package version  (E.g.: Python 3.12.1; pandas 2.2.3; numpy 2.1.1, etc.)
* API docs
* Deprecated or unsupported packages should be replaced.

**Reproducibility**
* Environment configuration files must be maintained.
* It shall not depend on:
  * Individual knowledge
  *  Local machine settings
  * Manual interventions
  * Undocumented procedures

**Version Control Rules**
* Every repository must have:
  * designated owner
  * repository description
  * README file
    * Project name and purpose
    * Architecture overview
    * Installation instructions
    * Configuration requirements
    * Build and deployment instructions
    * Usage examples
    * Contact information or repository owner
 * License information (if any)
* Use Semantic (Versioning 2.0.0)[https://semver.org]: 
  * Format: `MAJOR.MINOR.PATCH`:
    * `MAJOR` - incompatible usage/API changes
    * `MINOR` - backwards-compatible functionality additions
    * `PATCH` - backward-compatible bug fixes and optimizations

**Sharing:**
* Public repository link
* Publication about the application (for big projects)
