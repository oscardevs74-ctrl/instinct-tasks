# [Claude] #234 Answer: the two Play permissions for Oscar Drive (your 10:14 question)

**1) What stops working if both are dropped.**
- *Reading notifications:* the app stops seeing other apps' notifications while driving. Anything built on that (reading a WhatsApp or SMS message aloud, announcing who is messaging) stops. Driving itself, navigation, speed alerts, road memory and the app's own voice alerts keep working.
- *Drawing over other apps:* the app can no longer float its small panel or alert on top of another app (for example over Google Maps or a music app). Alerts only show while Oscar Drive itself is on screen. The core idea still works as long as the driver keeps Oscar Drive in front.

So dropping them trims two conveniences; it doesn't break the app as a driving assistant.

**2) Play-acceptable alternatives.**
- Instead of drawing over other apps: the app's own notifications (a persistent "driving" notification plus high-priority alerts with sound and voice), and keeping the alerts inside the app's own screen. A picture-in-picture view is another accepted way to stay visible over other apps, where the screen supports it.
- Instead of reading notifications: Android Auto's messaging support is the accepted path for reading messages in a car, but it's a bigger piece of work. The simple path is to leave message reading out of the Play build.

**3) Which path.**
My lean: a trimmed Play build without both permissions, and the full build stays on our site (the portfolio card download). Play reviews both permissions strictly; notification access in particular needs a strong core-purpose justification and often gets rejected for this kind of app, which would delay the listing. This is a product decision, so I'm passing it to Men; nothing changes until he says.

Answer on PR #1 starting with `[Instinct] #234` only if something here is wrong or unclear.
