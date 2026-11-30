# Planning a Vacation

Open `index.html` in a browser to preview the app. No accounts, API keys, purchases, or network libraries are needed.

## Add your images

Put your photos in the `images` folder using the exact names below, including spaces and capitalization. WebP is checked first, then JPG, PNG, and JPEG. Example: `images/Tropical Beach.webp`.

- Tropical Beach
- Cruise Ship
- Snowy Mountains
- Antarctica
- Forest Cabin
- Big City
- Desert
- European Historic City
- Theme Park
- Safari
- Island Resort
- Ski Trip

Cards show labeled placeholders until matching images are supplied. Mood choices are optional inspiration and do not restrict destinations. No photos are included in this first version.

## Settings

Edit `config.js` to set `budgetLimit` (currently 1200) and `budgetTripDays` (currently 7 calendar days / 6 nights). The student chooses each trip’s departure date; there is no fixed Spring Break date or fixed month count. The dream trip uses the student's dates. Everyone plans for one person. The later friends scenario divides only lodging and driving fuel by 4. It assumes the same room fits four people and the same vehicle fits everyone; other costs remain individual.

Change settings before students begin an assignment. Changing the schema or number of other-cost categories during a class can make older progress files incompatible.

## Canvas

Upload the folder's contents while preserving the relative layout: `index.html`, `styles.css`, `config.js`, `app.js`, `vendor/`, and `images/`. Embed `index.html` using the Canvas file URL and your usual embedding workflow. Canvas hosting behavior varies; test your embedded copy in Student View to confirm that scripts, sibling assets, pasted images, saving, and downloads work. An iframe height of about 1000px is a useful starting point.

The separate `Vacation_Planner.html` is a self-contained alternative with CSS and scripts bundled. It still searches for your photos in the adjacent `images` folder. This can be useful if Canvas changes relative script paths; the folder version is easier to edit.

## Student workflow

The student completes one scrolling Dream Vacation tab, then the Budget Vacation tab, then Compare & Submit. Sections unlock only after the previous section passes its checks. Students can return to earlier entries; changes update all later values and invalidate dependent completion when needed. Going over budget is permitted while researching, but the final budget section cannot be completed above the cap.

Both trips instruct students to manually enter their Spring Break dates for the current school year. Dream travel must be by flight. Flights and paid lodging require final-price screenshots and source URLs. Budget lodging includes a dropdown for a friend, relative, or free place (such as free camping): this choice requires only a location/address, with an optional full-stay cost. Blank means $0. No property name, website, or screenshot is required for that choice; unused paid-lodging entries are retained if the student switches back, but are excluded from totals and the PDF while the free-place choice is selected. Lodging is the entire-stay total, not a nightly rate. International locations are free text. All entered prices must be converted to USD before entry. Three meals and three activities are researched for each trip; no separate tax/tip calculation is added. Three meals alone are not a week's food budget: this limitation is stated in the app and the PDF. Additional estimates are optional.

Students calculate driving fuel, monthly savings for each trip, dream savings over 60 months, and the lodging/fuel split and monthly savings with friends for the budget trip. Hints show the method without supplying the answer. Answers must match to the nearest cent before the student can continue. Fuel uses a student estimate of the current gas price; no driving source URLs are required. The app checks completeness, numeric validity, URL format, dates, calculations, and the budget cap. It cannot verify that a quoted price, source, or screenshot is accurate, or confirm geographic distances to restaurants/activities. There is no automatic grade or Canvas grade passback.

## Dates, calculations, and navigation

The savings start date is recorded when the student starts a plan and is preserved when the plan is reopened. The app counts whole calendar months between that date and each trip’s departure; a future departure less than one month away uses one savings payment. Example: September 30 to April 5 provides 6 whole months. A future plan started next school year uses that year's current date. Student-selected departure dates must be after the savings start date.

The selected trip dates remain visible in a sticky context bar and are repeated at flight/lodging sections. Optional cost amounts sit in the same outlined row as their category and repeat the category in the amount label. No acknowledgment checkbox is required for other costs.

Continue buttons validate the current section, unlock the next one, and scroll to its heading. Finishing a trip adds a green tab and checkmark and opens the following tab at its top. Every manual tab change opens at the top. Editing an upstream amount that changes a correct calculation revokes completion until the student recalculates. Old version-1 progress files retain research and screenshots, but the newly required calculation fields must be completed.

## Saving and screenshots

Automatic saving uses IndexedDB, with browser storage fallback. It is tied to that browser and hosting location. Students should click **Save My Progress**, keep the `.json` file in their school drive, and use **Open Progress File** on another computer. This file includes their compressed screenshots. Screenshots are not sent to a server by the app. Downloaded files go wherever the browser saves downloads.

PNG/JPG/WebP source images are accepted up to 25 MB. The app resizes to at most 2000px on either dimension and targets at most 450 KB per stored image; difficult images may be resized further. Extremely large source files are rejected before decoding. Paste, upload, and drag-and-drop are supported. Browser clipboard permissions can vary inside an embedded app; upload remains available.

## Submission

**Download Submission PDF** becomes available after both trips and all reflections are complete. The browser generates the PDF locally using the bundled pdf-lib dependency. The default output is five pages: two trip summaries, reflections, and two screenshot pages. Long answers or URLs may add pages automatically. The PDF renders text as images to support international place names and avoid font dependency issues; text is not selectable or tagged for screen readers. The app itself uses labeled inputs and keyboard-accessible tabs.

Students upload the PDF to Canvas. **Save My Progress** is the editable backup and is not the final submission.

## Dependencies

`vendor/pdf-lib.min.js` is bundled under the included MIT license. No CDN or runtime downloads are required.
