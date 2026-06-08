---
"saleor-dashboard": patch
---

Fixed a regression where right-clicking a row in datagrid lists (e.g. a product name in the catalog) no longer showed the browser's "Open link in new tab" option, and middle-clicking navigated in the current tab instead of opening a new one. The invisible row anchor is now layered above the grid so native right-click and middle-click behave like a normal link again.
