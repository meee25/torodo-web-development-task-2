# Fix log

One row per ticket, in ticket order. Every ticket gets a status, including the ones you do not change.

**Status values:** `Fixed` · `Duplicate of WEB-xxx` · `Won't fix` · `Works as intended`

For `Fixed`, link the commit (open the commit on GitHub and copy its address). For the other statuses, write the reason in the "Root cause" column and leave the commit empty.

|Ticket|Status|Root cause (why it happened)|Fix (file and what you changed)|How you checked|Commit|
|-|-|-|-|-|-|
|WEB-101||||||
|WEB-102||||||
|WEB-103||||||
|WEB-104||||||
|WEB-105||||||
|WEB-106|Fixed|all badges were forced to have a green background.|removed background and text color.|refreshed the home page and checked running.|79c58fa013544f4eab632c024f4d5ac43af28441|
|WEB-107|Fixed|height was fixed about 270px|changed height to auto|refreshed the page|55e51e5ee1893a66154e0eb045e7fb0f79194db4|
|WEB-108|Fixed|lohapul jump link was pointing to an incorrect section id.|changed the id so it jumps to correct section.|clicked the lohapul link and verified it.|c1d25020d39548199ad817215d28af1bdfab48e7|
|WEB-109||||||
|WEB-110|Fixed |time formatting didn't add leading zeros to single digit hours or minutes.|updated the format() function to add a zero when require|verified that the time is displayed in HH:MM format |39dd14914467ef53a27864c8a65a976166d375ac|
|WEB-111||||||
|WEB-112|Fixed|fares page had the browser title set to "Untitled" and was missing metadata for link previews.|Added a page title,meta description.|checked the HTML head section for the correct title and metadata.|68aedec2da54789864f5d7a2ad903f56f4eab628|
|WEB-113||||||
|WEB-114||||||
|WEB-115||||||
|WEB-116||||||

## Notes

* Bugs you found that were not in any ticket (optional):
* One thing you learned about the browser's developer tools:

