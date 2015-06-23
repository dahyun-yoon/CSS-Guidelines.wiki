# Basic rules
## Subject Line
1. Should avoid use of certain spammy words. Some spammy words are:
> free, win, mortgage, insurance, act now, casino, limited time, coupons, click now, justin bieber, open immediately.

1. Do not use
> Numbers eg. 0, 10%, 1,000

1. Excessive use of punctuation!!!!!!!!!!!!!!!!!!!!!! Avoid exclamation points!!!!!!!!
1. Other such obvious ones eg. viagra, expletives...
1. If any of these words are required for the subject line to make sense, some publishers can run a spam filter test on the subject line. If the spammy words are not within the first few words of the subject line, they can sometimes be less harmful.
1. If you are ever sending two or more emails to any member, the subject lines must be noticebly different
> Subject Line   /   Open Rate   /   Comment
> * Funk n Sandi @ The Roxy on 3 March	`8%`	First Email
> * Funk 'n' Sandi @ The Roxy on 3 March	`6.3%`	Second Email
> * This Sat 3 Feb - Funk n Sandi @ The Roxy	`5.1%`	Third Email
> * Don't forget - Funk 'n' Sandi this Sat 3 Mar!	`3.5%`	Fourth Email

1. **ALL CAPS**, **crazy colors**, and **extra exclamation points!!!!**
1. Do not use : 
> Anything about getting money, paying less money, or money-back guarantees

1. Recommended maximum of **50 characters** (can be longer but text may be cut off in certain email clients). 
> Email Open and Click Rates, by Subject Line Length 	
> * 4~15(Length),`16.8(Open rate), 2.4(Click rate)` 
> * 16~27(Length),`13.4(Open rate), 2.2(Click rate)` 
> * 28~39(Length),`12.7(Open rate), 2.1(Click rate)` 
> * 40~50(Length),`10.7(Open rate), 1.6(Click rate) `
> * 51~(Length),` 11.1(Open rate), 1.7(Click rate)` 

1. The **best subject lines are straightforward**.　
> Subject Line   /   Open Rate   /   Comment
> * Preliminary Floor Plans for Southern Village Neighborhood Circle Members	`93%`	Timely information. Implied benefit for quick action. Over 50 characters in length
> * Your April Website Stats	`92.6%`	Timely and useful information
> * Idlewild Camp - Important Travel Information	`90.1%`	Information I need now.
> * Invitation for Murdoch, Brown, Rove & Johnson's Snow Ball	`89.7`	Party invitation. Personal and timely
> * MotorCycling Magazine Reader Survey	`88.1%`	High affinity to activity/experience
> * Announcing Paige Elizabeth Sullivan	`82.6%`	Birth Announcement: Personal and useful information.
> * Ship's Log #5: Parus Arrives in Phuket	82.1%	Personal and timely
> * Nautica in Rutland Opens Soon!	`79.9%`	New condos - valuable information to be first in line.
> * Updated Time Zones & Log On Information	`79.1%`	Required information
> * MICHAEL DRUCKMAN 1949-2007	`77.4%`	Obituary: Personal
> * Inside Football: Summer Training Camp Preview Issue  `74.3%`	Timely and useful information


***

## Basic rules to front-end-developer
* [`basic`](#basic)
* [`css`](#css)
* [`fonts`](#fonts)
* [`images`](#images)
* [`links`](#links)

## `basic`
1. Table based / structured HTML
1. Total size must **not exceed 300KB** including images
1. SWF files and iframes are allowed as they do not work in email html
1. Preferably no tracking pixels – they can upset some spam filters
1. Flat layer HTML ( no images are floated, no image maps )
1. **No Javascript.** It is disabled by most email clients anyway
1. **No stylesheets**
1. Image to text ratio: If an email is comprised of **more than 40% images than it starts to affect spam filters - the more images over this amount**, the more spam filters will be affected
1. S_afe **maximum width: 600px**
1. Sloppy code, extra tags, code pulled in from Microsoft Word

## `css`
1. No external stylesheets
1. No <!STYLE!> tags. They conflict with the <!STYLE!> tags in the template.
1. All CSS styling are to **be defined in-line,** below the body tag, not between the <head> tags
1. Font / background / border colours need to be specified hexadecimally (e.g “#000000“)
1. Hexadecimally specified **colours must use all 6 digits**, may not be abreviated (e.g “#000“)
1. Refrain from using header tags (<!h1!>, <!h3!>, <!h3!>) as they conflict with those of some email clients
1. Refrain from using paragraph tags **<p>, use </br> tags instead**
1. SPANs and DIVs should be used sparingly to achieve specific effects
1. Always define “font-family“ and “font-size“ with inline styling on every opening “<!table!>“ tag or <!td!> tag. Put font style definitions into heading (e.g. h1, h2), p, or a tags only when necessary
1. **Never use the font tag**
1. CSS shorthand is not acceptable: instead of “font: 12px/16px Arial, Helvetica” break this shorthand into its components of font-family, font-size, and line-height

## `fonts`
1. Always use web-safe font ( e.g Arial, Tahoma, Verdana, Times New Roman ) - fonts can’t be embedded so if an uncommon typeface is needed, then it will need to be done up as an image

## `images`
1. Too many images, or one single image and no text to balance it out
1. Images must use absolute paths. When you send through your solus HTML attach the images
1. **GIF, JPG, PNG images are the only safe image types**
1. Be aware that some email publishers do not support animated GIFs
1. All images must have descriptive “alt” tags
1. Images must be RGB
1. Exact sizes must be specified. The use of native “width“ and “height“ attributes are not allowed, this applies to CSS attributes too
1. Image must not have special characters or spaces in their file names. They may contain, but not begin with an underscore
1. If an image is the last element before a </!td!> tag then make sure it is directly before it, on the same line. Not on the line below
1. **Don’t use any 1px x 1px images**. `Spammers tend to use 1px x 1px images and as such this will increase the likelihood that your email is classified as spam`.
1. Background Images: Background images are ok as long as they are applied to the table structure, not in a “<!DIV!>“ or in a CSS style.
1. Background images won’t show up in every email client so use a “background-color“ as a backup. If you have text over your background image make sure that it will show up on the backup background colour. Don’t put a white background colour behind white text for example

## `links`
1. All URLs are to be prefixed with `"http://"` or `"https://"` and have their "target" attribute set to "_blank".

***
## `Self-checks`
* Lastly, before you send through your html and images could you please make sure to check:**
* That your HTML is all validated**
* That your HTML looks fine in Firefox, Internet Explorer, Chrome and Safari**
* If you turn off your images you can still tell what the email is about due to your images all having alt tags**
* The files are in a zipped folder with the images in a sub-folder named “images”**