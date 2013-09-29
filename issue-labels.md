There are 2 kinds of labels in the issue system, _issue types_ and _workflow status_.

Issue types
---

* **bug:** The issue describe a behavior that was never intended and that shouldn't happen.
* **feature:** The issue describe a behavior that isn't present yet but that we wish would be.
* **docs:** The issue describe an improvement to make to the documentation.

Workflow status
---

* **new:** This issue is new and hasn't been reviewed yet. For a bug, it means that it hasn't been reproduced, and for a feature request, it means it hasn't been accepted. There is no label for this status, but when a ticket doesn't have another status label, it is considered new.
* **accepted:** This ticket has been reviewed and accepted by the maintainer. It means that either the bug was reproduced or the feature was accepted for inclusion.
* **thinking:** This issue (most of the time, a feature) is still under discussion, either on whether it should be implemented, or on how to do it. For a bug, it might mean that it still needs reproducing, but, unlike the "hold" status, we don't say that it can't be reproduced.
* **hold:** Some external feedback is needed to either continue working on the issue, or to close it. Most of the time, it's a bug that can't be reproduced. It needs more details from people who experience the bug so it can be reproduced.

There used to be status for closed ticket (invalid and duplicate), but they didn't serve much purpose and were removed. Comments in the tickets indicate how they were processed.