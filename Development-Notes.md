
**Making Commits:**

Just push to Master so long as:
1. V1.0 is not yet released
2. Commits are roughly tested
3. New features or bug fixes in commits are complete (or kinda complete)
4. Changes to existing features are non-breaking of client code

Otherwise, consider creating a new branch, and making a pull request. This allows major changes to be tested before being released, and ensures that there is some kind of documentation about what's going on before wiki updates can be made. After the release of v1.0, all changes should be made in pull requests.

Major features should be reflected in documentation on the wiki. Note that with the custom sidebar, new pages must be manually added.

**Incrementing Version**

Versioning will follow the scheme: MAJOR.MINOR.PATCH

Prior to V1.0:

For new major features, and breaking changes, update version minor. For minor changes and bug fixes, update version patch (or just don't worry about it).

After V1.0:

For Breaking changes update version major. For new features update version minor. For bug fixes and minor refactors, update version patch.


**Coding Practices:**

In general:
* Code should be reasonably clear and concise
* Components should be modular, and easily refactored ES6-style classes
* Functions should be designed as promises whenever possible, useful, and sane