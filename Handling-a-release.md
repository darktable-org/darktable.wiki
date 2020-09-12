Preparing a release needs some time and a proper calendar.

The standard release is on Dec 25. A count down from this target date gives:

- **feature freeze** : mid-november
  - no more feature added into darktable
  - only fixes are accepted pass this date

- RC _n_ : just after the feature freeze
  - the RC _n_ releases can be created
  - a tag is created on the master branch : **release-x.y.0rc0**
  - RELEASE_NOTES & AUTHORS updated
  - created when needed until full freeze

- **string freeze** : end-november
  - no more strings changed in the code
  - the translators can start the final translation of all strings
 
- **full freeze** : mid-decembre
  - no more change in the code
  - the branch for the release is created
  - a tarball is created
  - the packagers can start building the binaries (Linux, Windows, MacOS)

- **final release** : Dec 25th