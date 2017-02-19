***

## # Introduction
  
To get an entry point into the _timeseries-core-lib_ have a look at the following link to the TimeseriesTest-Class.
This unit-test-class should give an introduction to the core-features and usage of the library.  
  
[TimeseriesTest.java](https://github.com/br4sk4/NevSuite-Backend-Microservices/blob/master/BaseComponents/Timeseries/timeseries-core-lib/src/test/java/net/naffets/nevsuite/test/unit/timeseries/core/timeseries/TimeseriesTest.java)  
  
***
  
## # The core-features of the library are:
- Management of a scalable series of ValueStatusPairs called ValueMap
- Basic arithmetic operations: Add, Subtract, Multiply and Divide on a timeseries
- Spread- and Compact- operations on a timeseries
- Measurement-Unit-Conversion based on the JScience-library
- Factories for constant- and random-value timeseries generation
  
***
  
## # Timeseries Test Results
![TimeseriesTestResults](https://github.com/br4sk4/NevSuite-Backend-Microservices/blob/master/.assets/TimeseriesTestResults.png)
  
***
  
## # Code-Snippet (TimeseriesTest.java)
```java
private class DTO {

	Timeseries<ValueStatusPair<Double, byte[]>> t1;
	Timeseries<ValueStatusPair<Double, byte[]>> t2;
	
}

private DTO initTest(
		Instant timestampFrom,
		Instant timestampTo,
		Double firstValue,
		Double otherValue) {

	DTO dto = new DTO();
	ValueStatusPairPlugin<Double, byte[]> valuePlugin;
	TimeseriesDataProvider<ValueStatusPair<Double, byte[]>> dataProvider;

	valuePlugin = new ValueStatusPairPlugin<>(
			new DoublePlugin(),
			new byte[8]
	);

	dataProvider = new TimeseriesDataProviderConstantValue<>(
			valuePlugin,
			new ValueStatusPair<>(firstValue, new byte[8]),
			TimeseriesPeriod.MIN15
	);

	dto.t1 = new Timeseries<>(
			valuePlugin,
			dataProvider,
			new TimeseriesInterval(timestampFrom, timestampTo)
	);

	dataProvider = new TimeseriesDataProviderConstantValue<>(
			valuePlugin,
			new ValueStatusPair<>(otherValue, new byte[8]),
			TimeseriesPeriod.MIN15
	);

	dto.t2 = new Timeseries<>(
			valuePlugin,
			dataProvider,
			new TimeseriesInterval(timestampFrom, timestampTo)
	);

	dto.t1.load(new TimeseriesInterval(timestampFrom, timestampTo));
	dto.t2.load(new TimeseriesInterval(timestampFrom, timestampTo));

	return dto;
}

private void doTest(
	TimeseriesInterval interval,
	Timeseries<ValueStatusPair<Double, byte[]>> timeseries,
	Double checkValue,
	Integer checkSize,
	Boolean debug) {
	
	SortedSet<Instant> keySet = new TreeSet<>(timeseries.getValueMap(interval).keySet());
	Instant checkTimestamp = Instant.from(interval.getTimestampFrom());

	assertEquals(checkSize.intValue(), keySet.size());

	for (Instant timestamp : keySet) {
		ValueStatusPair<Double, byte[]> vp = timeseries.getValue(timestamp);

		StringBuilder sb = new StringBuilder();
		StringBuilder statusHexString = new StringBuilder();
		for (Byte b : vp.getStatus()) {
			statusHexString.append(String.format("%02x", b));
		}

		sb.append(timeseries.getTimeseriesIdentifier())
				.append(checkTimestamp.plus(timeseries.getPeriod().toTemporalAmount()))
				.append(":")
				.append(vp.getValue())
				.append(timeseries.getUnit() != null && !timeseries.getUnit().equals(TimeseriesUnit.NONE) ? " " : "")
				.append(timeseries.getUnit() != null ? timeseries.getUnit().toMeasurementUnit().toString() : "")
				.append(":")
				.append(statusHexString.toString())
				.append("; ");

		if (this.logger.isDebugEnabled() && debug) this.logger.debug(sb.toString());

		assertEquals(checkTimestamp.toString(), timestamp.toString());
		assertTrue(checkValue.equals(vp.getValue()));
		assertEquals("0000000000000000", statusHexString.toString());
		checkTimestamp = checkTimestamp.plus(timeseries.getPeriod().toTemporalAmount());
	}
	
}

@Test
public void testAddOperationDay() {

	Instant timestampFrom = ZonedDateTime.of(2016, 1, 1, 0, 0, 0, 0, ZoneId.of("CET")).toInstant();
	Instant timestampTo = ZonedDateTime.of(2016, 1, 2, 0, 0, 0, 0, ZoneId.of("CET")).toInstant();
	TimeseriesInterval interval = new TimeseriesInterval(timestampFrom, timestampTo, ZoneId.of("CET"));

	DTO dto = this.initTest(timestampFrom, timestampTo, 1d, 1d);

	Long measureTimestamp = System.currentTimeMillis();
	Timeseries<ValueStatusPair<Double, byte[]>> timeseries = dto.t1.add(dto.t2);
	measureTimestamp = System.currentTimeMillis() - measureTimestamp;
	if (this.logger.isInfoEnabled())
		this.logger.info("AddOperation(Day): " + measureTimestamp.doubleValue() / 1000 + " s");

	doTest(interval, timeseries, 2d, 96, true);

}
```
  
***