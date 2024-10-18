# Purpose 

The use of Database.instance, static TimeSeriesDatabase within `TsdbAppTemplate`, and within the various GUI elements are interfering with testing, which is thus interfering with various moderization efforts.

## General ##

Use of Database.instance() is everywhere, nestled into deep dark corners. Conveniently just removing the function will let the compiler tell us where, but I suspect it will be a long slog to get all of them.

## Gui

Most of the GUI elements reference a static instance of their parent, however they are instantiated within that parent's constructor. This should be relatively simple to migrate to constructor based dependency injection.

1. There is one I found that already does this within the ComputationEdit interface, but only one of the lists.

## The plan

For now I will continue to review all the relevant code. I'm also in the process of trying to create some GUI tests and having injected depedency will make mocks easier, however I suspect they will be unfortunately bulky.

UPDATE: 2023-08-25

There are some GUI tests in place so there is now a framework for getting setup.
The SiteListPanel and Dialog appear to be the easier contender for migrating away from static references. It only uses `Enum`, `EnumValues`, and `Sites` who's retrieve can be trivially changed to functions in a "DecodesDatabase" interface.

This particular GUI also looks ripe for general improvement in code flow and determining how and what it renders. Once those above changes are in place and tests are written that will be a good next step; such as for CWMS dynamic columns for aliases and using the builtin Jtable sorting.

UPDATE: 2024-10-18

Over the last few months we've been needing to correct general GUI behavior and have been updating the various Models/Panels/Controllers/etc to take `Database` or `TimeseriesDb` as a parameter instead of getting the singleton. This will continue over time.