# RapidGO v1.11.00 Release Notes

**Release Date:** {{Month Day, Year}}

_A more reliable Pick/Verify order list, a clearer Receiving error, and better tracking of which handheld made a change._

## New Features & Improvements

### Order lists load more as you scroll

The Pick/Verify order lookup now loads the next set of orders when you reach the bottom of the list.

### Faster sorting and filtering

Sorting and filtering now work on the orders already on your screen, so you see results much sooner.

### Clearer messages when something goes wrong

RapidGO now tells you when it can't load the order list or can't check whether an order is in use.

- If the order list fails to load, you see the reason, the time, and a Retry button instead of an empty list.
- Orders show "Lock status unavailable" when RapidGO can't tell whether someone else is working on them.

### See which handheld made a change

RapidGO now identifies the handheld it is running on, so you can trace changes back to the device that made them.

- RapidGO records the device name and ID, plus the serial number and IMEI on Zebra handhelds that allow it.
- On Zebra handhelds, RapidGO requests access to the serial number and IMEI automatically after login.
- To see the device in your database change history, you need the updated Rapid CP API and the matching audit setup on your Counterpoint database.

## Bug Fixes

### Open orders were missing from Pick/Verify

If your company had many closed orders, the list showed only the oldest open orders. It now shows open orders, newest first. This fix requires the updated Rapid CP API.

### Order list could be empty or fail to load

Pick/Verify orders didn't always load on devices in time zones ahead of UTC, or when the server was slow to report which orders were in use. Orders now load in both cases. The fix for slow servers requires the updated Rapid CP API.

### Receiving failed with a confusing error

Receiving failed with a generic error when a unit on a purchase order didn't match any unit set up on the item. RapidGO now stops before sending, names the item, and asks you to correct the unit in Counterpoint. Receiving works the same as before when the units match.

### Crashes while filtering, sorting, or scrolling

The order list no longer crashes when you filter, sort, or scroll. The sort, filter, and refresh icons, which were missing, now appear.

### Opening an order someone else is using

When you open an order that someone else is working on, RapidGO now tells you and returns you to the list.
