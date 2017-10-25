This is how the library's maintainers (just one person at the moment!) review pull requests that add new languages.

1. Make sure the pull request has both language definitions and tests; ask for things that are missing.
1. Make sure the new language code is correct in [the list of ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) codes. It should be two characters.
1. Run each of the tests through Google Translate to make sure nothing offensive is present in the submission.
1. Review the code.
1. Merge the pull request and thank the author. If it wasn't added to the [credits list](https://github.com/EvanHahn/HumanizeDuration.js#credits), you can ask them how they'd like to be credited.
1. Deploy a new version of the library, typically with a minor version bump.