## Overview
Classes in this package extend `JPanel`. These classes establish the layout and logic for panels in the `FoodPantryManager` window.

## IUpdateOnSearch Interface
Several of the panels feature a search subsection at the top. These panels implement the `IUpdateOnSearch` interface. This interface has but one method, `updateforClient(Client c)`. The implementation of this method will update fields and information appropriately based on the provided `Client` object. This interface provides a generic interface into updating a panel based on a change in the active/selected client in the search subsection.