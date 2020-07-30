## Accordion clicks

These events are attached to any of our accordion elements which can be on any page

| Category  | Action | Label | Notes |
| ------------- | ------------- | ------------- | ------------- |
| "click"  | "accordion"  | accordion header string  | for current reporting |
| "accordion"  | "click"  | accordion header string  | for historical reporting |


## Is this page useful

We have a widget in the footer that asks users: Is this page useful? We send events to google analytics when they click Yes or No. The comments are collected separately in a database outside of GA. The Yes/No button clicks event data is:

| Category  | Action | Label |
| ------------- | ------------- | ------------- |
| "rating"  | "helpful"  | "yes" or "no"  |
