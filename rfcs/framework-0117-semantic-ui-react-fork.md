- Start Date: 2026-12-01
- RFC PR: [#117](https://github.com/inveniosoftware/rfcs/pull/117)
- Authors: Pablo Tamarit
- State: DRAFT

# Semantic UI React fork

## Summary

The [Semantic UI React](https://github.com/Semantic-Org/Semantic-UI-React) library is used in InvenioRDM, InvenioILS, and in shared Invenio JavaScript packages. The project is no longer maintained and suffers from documented accessibility issues. We propose that the Invenio community forks Semantic UI React. The scope of the fork is to migrate the CI/CD to GitHub Actions using a supported versions of Node.js, to upgrade runtime dependencies compatibilities (e.g. React 19 support), and to fix accessibility issues. Invenio modules will adopt this fork via a major release chain.

## Motivation

As a developer, I want to be able to use the latest version of React, and create accessible user interface, without having to fully rewrite the user interface to use a new component library.

## Detailed design

### Alternative fork

### Fork name

### Modules adoption

## Example

## How we teach this

## Drawbacks

## Alternatives

## Unresolved questions

## Resources/Timeline

Long-term maintenance of the fork on a best effort basis.

Timeline:
* Fork in December 2026
    * CI/CD
    * Publish beta to npm
    * React 19 compatibility
    * One accessible component
* Temporary module adoption in January 2027
    * Long-running branches
    * Zenodo Sandbox
* Finalization in Q1 of 2027
    * Publish 3.0.0 to npm
    * Major releases of modules
    * Global adoption in InvenioRDM v15
* Accessibility improvements from then on
    * Component by component
    * Released as patch versions
