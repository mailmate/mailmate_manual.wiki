## UID Mismatch

You are probably reading this because you got an error message like this from MailMate:

	Detected mismatch in UIDs received from server (previous value: X, new value: Y).

The problem is that `X ≠ Y` and this makes it impossible for MailMate to reliably continue to synchronize the mailbox. If MailMate ignores the problem by assuming that `X` or `Y` is the correct value then there is a risk that the mapping between emails on the server and locally is going to be incorrect. Implicitly, this means that the user might, e.g., delete wrong messages in the future — even worse, the user might not notice that this happens for a very long time.

The problem has been reported and discussed [here](https://freron.lighthouseapp.com/projects/58672/tickets/1832) and the bug itself has been described in a blog post [here](...).

It might help if you use the Yahoo webmail client to clean up the mailbox. Maybe empty it if the junk or trash mailbox is involved.

If you think you have helpful information about the issue or maybe some kind of workaround then please contact me (the developer) using “Help ▸ Send Feedback”.
