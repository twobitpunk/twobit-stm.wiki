# TODO:
* The Screen Time Manager needs a better name. Maybe.
* Using `USERNAME` as the key for looking up users is not very clever since the same person may have different `USERNAME` across different machines. It would be better to use the Microsoft account name or at least have it as an option. _This is now fixed and MS account name is now the default._
* It would be nice to have a better way of detecting whether a session is locked. At this point, I just look for logonui.exe in the tasklist but that is not very robust. If, say, two users share a computer and user one locks the machine, user two can still log on. This will cause the detection to fail since `logonui.exe` will be running even though there is an active session. _This is fixed - the best way seems to be to make a hidden window that listens for event and then filter the session change events. Seems to work just fine._
* The monitor GUI app might be nicer but OTOH, the current version is very unobtrusive.

