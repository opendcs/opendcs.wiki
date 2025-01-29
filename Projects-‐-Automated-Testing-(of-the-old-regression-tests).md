As a note, this list was pulled from the CWMS Regression test suite, the OpenDCS-Postgres and CWMS are similar and thus seemed like a good start.
HDB will likely need similar test; however, the number for "old test name" here is in reference to the file at https://github.com/opendcs/opendcs/discussions/348


|Old Test Name|New Test Name|Description|XML|OpenDCS-Postgres|OpenDCS-Oracle|CWMS|HDB|Sqlite (future 8.0+)|
|-------------|-------------|-----------|---|----------------|--------------|----|---|--------------------|
|001          |DecodesTest::test_humanReadable|Read file data for OKVI4 and convert to human-readable|done|done|done|done| |  |
|002||Read data and store into time series database|--|done|done||done|
|003||Test aggregate upper/lower bounds for closed and open intervals|--|
|004||Test group-triggering of computations|--
|005||Test subsample to hourly followed by 24-hour running average|--|
|006||Reservoir/Dam computation Chain (No python)|--|
|007||ABS Rnage Validation check|--|
|008||Scalar Adder with 2 inputs and 2 comps, one with input offset|--|
|009||Validation where input and output refer to same time series|--|
|010||Test Choose One Algorithm|--|
|011||Test Bridge Clearance Algorithm|--|
|012|CompProcTestIT::test_incremental_precip|Precip Computations|--|done|done|done|
|013||?|
|014||CwmsRating computation|--|--|--||--|--|
|015||CwmsRating multiple independent parameters|--|--|--||--|--|
|016||(currently disabled in test suite) Test of fill computation|--|
|017||Test unit handling in comps|--|
|018||Endless loop during CST-->CDT transition|--|
|019||DatChk properties|--|
|020||Site name length, unit conversion issues|--|
|021||DATCHK with irregular input|--|
|022|DecodesTests::test_HydroJsonTest|Input from file output Hydrojson|done|done||staged||
|023||(Disabled in suite) Conditional Ratings, range choice, simple math expressions|--
|024||Expression Praser Datchk variation|--|
|025||Datchk Variations|--|
|026||Datchk Variation form NAE|--|
|027||Validation tests|--|
|028||CopyNoOverwrite|--|
|029||Delta Values under `IF_MISSING=PREV`|--|
|030||Validation computation|--|
|031||Subsample across daylight savings changes|--|
|032||datchk with irregular output|--|
|033||Screening (with Python algorithm)|--|
|034||Conditional Rating (with Python algorithm)|--|
|035||Reservoir computation chain (with Python)
|036||SumOverTime closed interval with Psuedoregular data|--||||?|
|037||Python chain with middle as input+output|--|
|038||Group Computations|--|
|039||Test Multiply/Divide algo|--|
|040||rewriting triggers comp|--|
|041||TabRating <0 with linear interp|--|
|042||Wildcard group comps|--|
|043||Test Screening (CwmsScreening)|--|
|044||
|045||Test Reservoir Elevation (note in folder config only has mult comp. may depend on other config)|--|

