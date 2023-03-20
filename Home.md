This is the Wiki for HDRI Calibration Tool.

The HDRI Calibration Tool was designed to automate the process of merging multiple LDR images together and generating an HDR image. It is not a standalone app, and is meant to be used alongside the app Radiance. This is an entirely free, open-sourced application developed by a small group of undergraduate Computer Science students at Oregon State University.

To read more about the process of generating an HDR image from LDR image input, see the research paper by Clotilde Pierson [here](https://drive.google.com/file/d/1qsz_XRwYatku_1YtNC-kbFxNRNs4Izno/view?usp=sharing).

To read more about how our application interacts with Radiance (Back-End), please visit the page [here](https://github.com/zimmermannliam/radiance_pipeline/wiki). 


***

## Authors and Contributors
_The authors and contributors are listed
Authors are the ones having conceptualized the project
Contributors are the ones coding it. A contributor can be an author. If you use GitHub, look into best practices for citing authorship and contributions._

Author: Dr. Clotilde Pierson

Contributors:
* Liam Zimmermann
* Xiangyu Li
* Nathaniel Klump


***

## Problem Scope Background
_The problem being addressed by your project/product is clearly stated and relevant for your audience
You can frame this as a question to hook your audience, e.g., "Have you ever struggled with X?" or a statement, or even better, a relevant case study to illustrate_

In the field of Architectual Design, researchers use High-Dynamic Range (HDR) images to learn more about lighting in an environment. HDR cameras are very expensive, but there is also a way to merge multiple Low-Dynamic Range (LDR) images of varying exposures into a single HDR image using free software called Radiance.

Currently, the way to utilize Radiance for this process is through the Command-Line Interface, which can be intimidating for those who are unfamiliar with it.

Our tool serves as a user-friendly GUI that runs a pipeline of Radiance commands so that people of varying technological experience can generate their own HDR images.

***

## Why Use Our Tool?
_The value proposition (VP) of your project/product is clearly stated and meaningful for your audience
Don't have a "value proposition" section in the page. Instead, have something like "Why X?" or "How is X different?", or simply list key VPs with a description. It should be self-explanatory._

Our tool is open source and free to use. It performs HDR image merging according to the validated process outlined in [0]. In addition, it has been user tested by 3 user evaluation studies, with volunteers ranging from graduate students in the field, familiar with this process, to undergraduate students who were brand new to this scope. With their input, we were able to adjust our design to be clear and simple to use for many.


***

## Contact Informantion
_There is one section or link/call to action (CTA) for visitors to contact you
This can either be an email address, a form, a link to create a new GitHub issue or discussion, a link to Discord, or any other meaningful means of communication for your audience. Think about the type of users that will reach out. You can have multiple options._

Use the [issues](https://github.com/XiangyuLijoey/HDRICalibrationTool/issues) tab to submit an issue.

If necessary, you can contact the author Clotilde Pierson via email here:
[Clotilde's preferred contact info]


***

## Navigating the Wiki
_There is one section or link/call to action (CTA) for your visitors to find help, for example (a link to) the documentation.
The documentation does not necessarily need to be on the same page. Finding support either by contacting you or browsing the docs should be easy._

This wiki has other pages that you can utilize to learn more about the app:
* See the "Installation" section for Windows, MacOS, and Linux installation guides and video tutorials (coming soon).
* See the "Making Of" section to learn more about how this application was created, documentation, and what went into the design.
* Our "Step by Step Guide" section has more infor for each step of the user input.

***

[0] https://www.tandfonline.com/doi/full/10.1080/15502724.2019.1684319