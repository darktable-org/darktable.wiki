This is a proposal of labels for triaging issues (bugs and feature requests) in a meaningful way, in order to let new contributors find topics to work on depending on their area of expertise and interests:

## All issues

* **Scope**: _what part of the workflow is the issue about ?_
  * UI: _user interface and interactions_
  * CLI: _running darktable in command-line_
  * image processing: _correcting pixels_
  * digital assets management: _files, collections, archiving, tags, etc._
  * hardware support: _dealing with drivers and external devices: GPU, printers_
  * software support: _wiring external libs and software: LittleCMS, colord, G'MIC, enfuse/enblend, etc._
  * performance: _doing everything the same but faster_
  * color management: _ensuring consistency of colour adaptation through display/output profiles_
  * OS support: _making darktable work on particular operating systems_
  * code base: _making darktable source code easier to manage_ 
  * translation: _make darktable international_
  * camera support: _adding WB and raw support for new cameras_
  * noise profiles: _adding noise profiles for new cameras_
  * user manual: _improving the documentation_
* **Difficulty**: _how hard will be the change ?_
  * hard: _big changes across different parts of the code base_
  * average: _some changes across different parts of the code base_
  * trivial: _some changes in a couple of functions_
* **Priority**: _how urgent is this ?_
  * high: _core features are broken and not usable at all, software crashes, …_
  * medium: _core features are degraded in a way that is still mostly usable, software stutters…_
  * low: _core features work as expected, only secondary/optional features don't_

## Bugs only

* **Reproducibility**: _how consistent is the bug ?_
  * confirmed: _a way to make the bug re-appear 99% of times has been found_
  * random: _the bug appears more than 30% of times but the causes are still unclear_
  * peculiar: _the bug seems to affect only a specific target and cannot be reproduced elsewhere_
* **Understandability**: _do the developers have enough info to start working ?_
  * clear: _devs have a complete bug report with all the relevant info to start fixing_
  * incomplete: _devs lack some important info to start fixing_
  * unclear: _devs lack most or all important info and can do nothing, the report will be closed after 2 weeks if not improved_
* **Follow-up**: _how advanced is the fix ?_
  * pending: _someone needs to start working on that_
  * work in progress: _someone is currently working on that, check with them before taking over_
  * won't fix: _the bug needs a fix outside of the scope of darktable, at a theoretical level (maths/physics), or needs a complete rewrite of the application_
  * upstream: _the bug needs a fix outside of the scope of darktable, in an external lib or in a driver_
  * invalid: _the bug is not a bug, but a feature. Such bugs are usually a hint that the user manual should be improved (or read)_

## Features requests only

* **Feature kind**:
  * new: _new features to add_
  * enhancement: _current features to improve_
  * redesign: _current features to rewrite_