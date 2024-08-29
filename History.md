# History

The [Greatest International Scavenger Hunt (GISH)](https://gish.com/) is an annual week-long competitive media [scavenger hunt](https://en.wikipedia.org/wiki/Scavenger_hunt).  Teams of nine to 15 competitors earn points by submitting photos and videos of themselves completing prompts from a list published at the beginning of the week.

This project was created during [GISH](https://gish.com/) 2021 in response to item #64:
> On Supernatural, they always said, “Don’t pull the thread!” We say pull the thread. Create a portrait of a Supernatural character out of a single thread, in the style of Slovenian artist [Cvern](https://www.instagram.com/cvernart/).

There is always some interpretation of item descriptions required.  In this case I chose to go literal.  Start by hammering nails into a piece of wood following a circular pattern. Then wrap a long length of thread around those nails to create an image.

I felt more confident applying my programming skills toward this task rather than relying on pure artistic ability. As a result I spent a couple days during the hunt writing the initial version of this app. Its purpose is calculating how to recreate a digital image by routing thread around a circle of nails.

[GISH](https://gish.com/) was created by [Supernatural](https://en.wikipedia.org/wiki/Supernatural_(American_TV_series)) actor [Misha Collins](https://en.wikipedia.org/wiki/Misha_Collins). I therefore chose to reproduce an image of his character, [Castiel](https://en.wikipedia.org/wiki/Castiel_(Supernatural)).
![Image of the Supernatural character Castiel](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/castiel_4.jpg)

My initial test to produce a set of nail wrapping directions was estimated to complete after running for about two days. This was unacceptable since I wanted to iterate through several versions continuously improving the results, and there was a hard deadline for [GISH](https://gish.com/) submissions at the end of the week. A quick optimization pass brought calculation time down to the 20-30 minute range. That seemed acceptable for the immediate goal.

By the end of [GISH](https://gish.com), I was getting pretty decent results.
![Screenshot of the first version of the Gish Thread Art application](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/app_first_version.jpg)

Sadly I reached this point only one hour before the [GISH](https://gish.com) submission deadline. I had performed some initial work on construction of a circular frame of nails while waiting for calculations to complete. Unfortunately there was not enough time remaining to finish construction and actually wrap the thread. Instead I simply used a screenshot of my application.

After completion of [GISH](https://gish.com) 2021, I was able to dedicate additional time toward improving my application. Further optimization brought execution time down to a couple minutes. Improvements to the user interface simplified data entry and reduced error potential. It was shared here once I felt someone other than myself could find it useful.