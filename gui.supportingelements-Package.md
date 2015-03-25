## Overview
This package contains some generic elements used across the GUI. This includes a generic `DatePanel` and `TimeTextField` as well as the `SearchPanel` and its underlying data model.

## DatePanel and TimeTextField
The `DatePanel` has comboboxes for the month and day and a freeform text field for the year. This class includes validation checking and can be configured so that the month and day comboboxes have an "All" option.

`TimeTextField` is another generic element. It also has validation checking. It requires four digits. It does not use AM or PM. It assumes times entered from 12:00-07:59 are PM and times entered from 08:00 to 11:59 are AM.

## SearchPanel
The `SearchPanel` is used across several of the tabs in Food Pantry Manager. The `SearchPanelModel` is the underlying data model that facilitates the data search results being the same across multiple tabs and inside different `SearchPanel` objects. `SearchPanel` handles dispatching the selected client to its parent panel, which propagates the change to other panels with a `SearchPanel`.