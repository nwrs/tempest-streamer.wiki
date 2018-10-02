Once Tempest Streamer has started and inserted data into Elasticsearch the following 3 steps are required to configure the Kibana dashboards:

1. Create Index Patterns
2. Import Visualisations
3. Import Dashboards

# 1. Create Index Patterns

1. Within Kibana navigate to Management -> Index Patterns
2. Select 'Create Index Pattern':
![](https://github.com/nwrs/tempest-streamer/blob/master/docs/images/screenshots/index-patterns.jpg)

3. For each index enter the name then 'Next Step', select 'timestamp' then click 'Create index pattern'

![](https://github.com/nwrs/tempest-streamer/blob/master/docs/images/screenshots/create-index.jpg)

![](https://github.com/nwrs/tempest-streamer/blob/master/docs/images/screenshots/index-timestamp.jpg)

As required links can be created as follows:

![](https://github.com/nwrs/tempest-streamer/blob/master/docs/images/screenshots/inf-links.jpg)

# 2. Import Visualisations

Navigate to 'Management' -> 'Saved Objects' -> 'Import'. Browse to the tempest-streamer/elasticsearch directory of the release or code distribution and select 'visualization.json', click 'Yes, overwrite all objects'.

Select the appropriate index pattern for each visualisation as below then 'Confirm all changes':

![](https://github.com/nwrs/tempest-streamer/blob/master/docs/images/screenshots/vis-import.jpg)

# 3. Import Dashboards

Navigate to 'Management' -> 'Saved Objects' -> 'Import'. Browse to the tempest-streamer/elasticsearch directory of the release or code distribution and select 'tweet-dashboard.json', click 'Yes, overwrite all objects'.

Repeat above step with 'mapping-dashboard.json'.

The visualisations and dashboards should now be available for viewing/editing.