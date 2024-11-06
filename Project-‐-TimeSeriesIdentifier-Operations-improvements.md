As stated in https://github.com/orgs/opendcs/projects/37, the current TimeSeriesIdentifier and CTimeSeries classes have too much information about the implementation. The primary reason for this is simply history. One implementation existed, and then the system was expanded to several more in the fasted way possible to meet deadlines.


# CTimeSeries

CTimeSeries should be an incredibly simple construct that wrap the identity of a time series and it's representative data.

```mermaid
classDiagram
class CTimeSeries {
  displayName*
  sdi*
  tableSelector*
  interval*
  modelId*
  modelRunId*
  briefDescription*
  properties*
  timeSeriesIdentifier*
  unitsAbbr
  computationId
  varsList
  taskListRecordNumbersList;
  dependentCompIds
}
```

The initial items in italic, are all found in the TimeSeriesIdentifier. What's more is that modelId, tableSelector, sdi (SiteDataTypeId), and modelRunId are all HDB specific. Interval is shared. 

The current TimeseriesIdentifier chain are as follows (OpenDCS-Postgres and CWMS both use CwmsTsId).

```mermaid
classDiagram
class TimeSeriesIdentifier {
   +getUniqueString()
   +getKey()
   +setKey()
   +getSite()
   +setSite()
   +getDataType()
   +setDataType()
   +getPart()
   +setPart()
   +getDisplayName()
   +setDisplayName()
   +getStorageUnits()
   +setStorageUnits()
   +getDescription()
   +setDescription()
   +getBriefDescription()
   +getInterval()
   +setInterval()
   +getDataTypeId()
   +checkValid()
   +getTableSelector()
   +setTableSelector()
   +matchesParm()
   +getParts()

   +equals() 
   +getSiteName()
   +setSiteName()
   +getSiteDisplayName()
}

class HdbTsId {
   +getModelId()
   +setModelId()
   +getModelRunId()
   +setModelRunId()
   tsId
   sdi
   interval
   tableSelector
   modelId
   dataType
   displayName
   unitsAbbreviation
   description
   modelRunId
   site
   siteName
}

class CwmsTsId {
    tsCode
    site
    siteName
    dataType
    paramType
    interval
    duration
    version
    description
    versionFlag
    utcOffset;
    storageUnits
    siteDisplayName
    displayName
    active

    storageTable : used by OpenDCS database implementation
    storageType  : used by OpenDCS database implementation
    allowDstOffsetVariation : used by OpenDCS database implementation
    offsetErrorAction : used by OpenDCS database implementation

    intervalObject
    durationObject
    site
    baseLocation
    subLocation
    baseParam
    subParam
    baseVersion
    subVersion
    
}

TimeSeriesIdentifier <-- HdbTsId
TimeSeriesIdentifier <-- CwmsTsId

```

While a bit long graphically, you can see that only HdbTsId uses the concept of modelId, modelRunId, and tableSelector. Internally table selector is used as a short cut and specific elements that match the concept close even from CwmsTsId are added to the tableSelector string in CTimeSeries. But that brings up the question again, why does CTimeSeries care? 

In theory anything that needs to happen to or with a CTimeSeries should be determinable by the TimeSeriesIdentifier. However this is not currently the case.

Units makes sense. the TimeSeriesIdentifier units are specifically identified as "Storage Units", or in what unit representation the value is saved as to the database. For example in CWMS everything is stored in metric, always, so an elevation measurement would be saved in meters, while operations are commonly done in feet.

CTimeSeries should likely be the following:

```mermaid
classDiagram
class CTimeSeries {
  timeSeriesIdentifier
  values
  units : The units to which values in this timeseries object either are in or should be converted to before added to.
  computation : it may useful to know from what this timeseries as generated
  taskListRecordNumbersList : 
  dependentCompIds
}
```

Additional The TimeSeriesIndentifier interface should always provide the following information

```mermaid
classDiagram
class TimeSeriesIdentifier {
   getUniqueString()
   getDbKey()
   getInterval() : All time series have a defined interval. It may be expliclity "undefined" (CWMS calls this Irregular) but it is not vague.
   getDuration() : Any averaged data has an interval. Commonly it is the same as the interval as the data, but this is not required in general. It *MUST* be different than the interval in cases like Center Moving Averages.
   getDataType() : However, in a change from current design, what's returned should be an OpenDCS defined standard that downstream systems implement. *OR* 
we need to expand the datatype interface to provide appropriate information. This defines things like if it's averaged data, instaneous, a total, etc
   getStorageUnits() : it is beneficial to know the default units of data.
   getProperty() 
   setProperty() : as we cannot handle every case in the interface it should be relatively easy for implementations to define additional thing and retrieve them.
}
```

Blunt reminder, or perhaps assertion, in the context of a time series, an interval is *not* a duration. They can't generically be assumed to be the same and each contains different key information required for certain operations.

The goal here is not for everything implementation to be the same and always use the same Algorithms. But OpenDCS should be able to provide multiple default algorithms that do interesting things without either guessing what a key element should be, or knowing downstream implementation details.

A given implementor should feel comfortable making custom algorithms that address specific concerns without having to tweak OpenDCS internals.


# Some definite challenges

- For the modelId, these are set by properties on each computation. Presumably any such property could be set automatically by the engine but how would it know it should do so? Just setting everything every time is at best wasteful.

- We need to define a shared language that can be used. (The developers, the end users should be able to continue on with their current methods.)

- This will add complexity to the GUI models and definition. Instead of the GUI code making the required tweaks perhaps we can find a way to punt that to the implementation.