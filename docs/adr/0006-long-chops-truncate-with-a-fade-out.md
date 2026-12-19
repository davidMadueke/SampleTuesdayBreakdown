---
status: accepted
---

# Long Chops truncate with a fade-out

Any Chop longer than a global duration cap is truncated at that limit with a fade-out when played, both in its Passage and in its Flip. That cap defaults to 15 seconds and can be changed.

A producer can still declare a long region, such as a one-minute vocal stanza, as a single Chop. The Breakdown plays only up to the cap and fades out instead of running the full minute.

Playing long Chops in full was rejected because one long stanza stretches both the Passage and the Flip past what the Breakdown needs. Capping only the Flip was rejected because the Passage would still play the entire stanza. Capping a whole Flip regardless of Chop count was rejected because a sequence of short Chops is not one long stretch. Hard-cutting without a fade-out was rejected because it sounds like an unintended splice.
