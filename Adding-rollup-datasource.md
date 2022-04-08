We can load the roll-up datasource to druid either from the Druid UI or by creating supervisor spec

## Druid UI
Select 'Load Data' from the top menu and connect to kafka

* Bootstrap servers = **kafka:9092**
* Topic = **"The name of the kafka topic we want to load"**

Druid will then load a preview of the data that exists in that topic.
We can then follow the loading process as presented in the UI
Connect and parse raw data

Transform data and configure schema → Tune parameters → Verify and submit → Edit spec

During the 'configure schema' step, you can enable roll-up.
Druid will try to pre-aggregate data before indexing it to conserve storage. The primary timestamp will be truncated to the specified query granularity, and rows containing the same string field values will be aggregated together.
If you enable roll-up, you must specify which columns are dimensions (fields you want to group and filter on), and which are metrics (fields you want to aggregate on).