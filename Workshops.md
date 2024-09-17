This is a place to reference various meetings, discussion, and presentations that may have happened.

# 2024 Fall: In-Person: Sep 17-19, Moline, IL (WIU)
The Sub OpenDCS Working Group and USACE Development Team will be hosting a workshop this coming Fall September 17-19 (Tues-Thu). It will be held in Moline, IL.  Please see attached documentation to learn more about the goals of the workshop and tentative agenda.  Registration is required.  Please use the link: https://forms.osi.apps.mil/r/VF9NWFa81L to register by Friday May 10th, 2024.

[OpenDCS_2024_Workshop_Sep17-19_Info.pdf](https://github.com/opendcs/opendcs/files/14948309/OpenDCS_2024_Workshop_Sep17-19_Info.1.pdf)

Survey Day 1: 
https://forms.osi.apps.mil/r/aNNAxCSxdE 

## Tuesday 9/17/24

## Wednesday 9/18/24

## Thursday 9/19/24

# 2023 Fall: Virtual- Aug 29
[OpenDCS Virtual Workshop Agenda (8-29-23).pdf](https://github.com/opendcs/opendcs/files/12475376/OpenDCS.Virtual.Workshop.8-29-23.pdf)

[Webinar_OPENDCS_WebScrappingOverview_2023_08-29.pptx](https://github.com/opendcs/opendcs/files/12475391/Webinar_OPENDCS_WebScrappingOverview_2023_08-29.pptx)

[Webinar_OPENDCS_UsingOPENDCSScreeningEditor_2023_08-29.pptx](https://github.com/opendcs/opendcs/files/12475393/Webinar_OPENDCS_UsingOPENDCSScreeningEditor_2023_08-29.pptx)

[CO-OPS OPENDCS Migration -2023-08-07.pptx.pdf](https://github.com/opendcs/opendcs/files/12475407/CO-OPS.OPENDCS.Migration.-2023-08-07.pptx.pdf)

[Notes - Virtual OpenDCS Workshop.pdf](https://github.com/opendcs/opendcs/files/12475502/Notes.-.Virtual.OpenDCS.Workshop.pdf)

# 2022 Fall: Virtual - Nov 1
[CO-OPS OPENDCS Migration.pdf](https://github.com/opendcs/opendcs/files/9922584/CO-OPS.OPENDCS.Migration.pdf)

[CO-OPS Primary Data Pathways.pdf](https://github.com/opendcs/opendcs/files/9922585/CO-OPS.Primary.Data.Pathways.pdf)

[CO-OPS GOES Message Format.pdf](https://github.com/opendcs/opendcs/files/9922586/GOES.Message.Format.pdf)

[CENWP OpenDCS Summary.pdf](https://github.com/opendcs/opendcs/files/10125460/CENWP_OpenDCS_efforts_summarized.pdf)

[Agenda - OpenDCS Virtual Workshop.pdf](https://github.com/opendcs/opendcs/files/9922595/Agenda.-.OpenDCS.Virtual.Workshop.pdf)


# 2022 Spring: In-Person: Apr 26-28, Davis, CA (HEC)

The USACE Hydrologic Engineering Center hosted a 3 days in-person and web based workshop for users and developers to discuss current and future issues with OpenDCS.

[[Agenda|/files/HEC2022/OpenDCS Workshop - Apr 26-28 - Davis, CA -Agenda.pdf]] that was mostly followed

The workshop was recorded but some information sanitation and bleeping is require so they will be uploaded and linked at a later date.

## Tuesday



[[What Is OpenDCS|/files/HEC2022/WhatIsOpenDCS.pptx]]

[[What is a Timeseries|/files/HEC2022/What is a timeseries.pptx]]

Decodes - GOES pseudo binary and ASCII

[[Decodes - Web|/files/HEC2022/OpenDCS Workshop - Apr 26-28 - Davis, CA -Agenda.pdf]]

Decodes - SHEF  (no slides, all in recording)

In the afternoon the developers, which had never all been in the same room before, got together to discuss
current and future issues. 

Amongst them we learn that one user had rewritten a tool called DCPMonitor that is a part of OpenDCS (not directly in the opendcs/opendcs repo)
and another was about to. Both were unaware of DCPMonitor nor did they think to ask at the time. This is here as an example of why is it good to have 
centralized places to list software and requirements.

Some decisions were made:

- keep ant as the build tool but make sure anyone starting can run a simple command to compile.
- move documentation from word documents to ReStructured Text and read-the-docs
- Our Java GUI client will stay even after we fleshed out the rest_api and web ui.
- Logging, the logging structure will be investigated but likely stay as-is.
- we will investigate create LRGS/Decodes DataSources for the various gov't dbs APIs (CWMS, HDB, USGS) to assist in data transfer between agencies and other real-time data users who use that data.

## Wednesday

[[DECODES at Great Lakes (USACE LRE)|/files/HEC2022/HEC_OPENDCS_GreatLakesWebData_2022-04.pptx]]

Informal Discussion of DECODES and the DECODES language.

[[Computation Processor|/files/HEC2022/OpenDCS Computation Processor.pptx]] - NOTE: unfinished due to time constraints but the basic idea is there

[[USBR HDB Database|/files/HEC2022/2022WhatIsHDB.pptx]]

[[Python Algorithms|/files/HEC2022/CCP-Python.pptx]] - given by Alex Flanigan

## Thursday

Creating java algorithms - short overview; no presentation

[[Development of OpenDCS|/files/HEC2022/The Future of Opendcs.pptx]] - originally given a the December STIWG; discusses ways vendors and others can contribute.

[[Splitting up computations|/files/HEC2022/OpenDCS - Splitting Computations - 2022-04-28 - Daniel Osborne.pptx]]

We continued discussing various needs like release cycles and communications channels for users and developers to get help.




