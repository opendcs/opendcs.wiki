# Purpose 

The use of Database.instance, static TimeSeriesDatabase within `TsdbAppTemplate`, and within the various GUI elements are interfering with testing, which is thus interfering with various moderization efforts.

## General ##

Use of Database.instance() is everywhere, nestled into deep dark corners. Conveniently just removing the function will let the compiler tell us where, but I suspect it will be a long slog to get all of them.

## Gui

Most of the GUI elements reference a static instance of their parent, however they are instantiated within that parent's constructor. This should be relatively simple to migrate to constructor based dependency injection.

1. There is one I found that already does this within the ComputationEdit interface, but only one of the lists.

## The plan

For now I will continue to review all the relevant code. I'm also in the process of trying to create some GUI tests and having injected depedency will make mocks easier, however I suspect they will be unfortunately bulky.