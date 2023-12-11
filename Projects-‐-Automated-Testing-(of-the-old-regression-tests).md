|Old Test Name|New Test Name|Description|XML|OpenDCS-Postgres|OpenDCS-Oracle|CWMS|HDB|Sqlite (future 8.0+)|
|-------------|-------------|-----------|---|----------------|--------------|----|---|--------------------|
|001          |DecodesTest::test_humanReadable|Read file data for OKVI4 and convert to human-readable|done|done| |staged| |  |
|002||Read data and store into time series database|--|||
|003||Test aggregate upper/lower bounds for closed and open intervals|--|
|004||Test group-triggering of computations|--
|005||Test subsample to hourly followed by 24-hour running average|--|
|006||Reservoir/Dam computation Chain|--|
|007||ABS Rnage Validation check|--|
|008||Scalar Adder with 2 inputs and 2 comps, one with input offset|--|
|009||Validation where input and output refer to same time series|--|
|010||Test Choose One Algorithm|--|
|011||Test Bridge Clearance Algorithm|--|
|012|CompProcTestIT::test_incremental_precip|Precip Computations|--|Staged||Staged|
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
