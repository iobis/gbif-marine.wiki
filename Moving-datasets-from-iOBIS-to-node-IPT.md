### Create a new resource

![](create_resource.png)

### Connect to database

Click `Connect to database` in the `Source Data` panel.

![](source_data.png)

Enter the database credentials and the query (make sure the resource id is correct). Then click `Analyze`, and finally `Save`.

![](query.png)

The query should look like this:

```sql
select *
from obis.vdarwincore
where "OBIS_Resource_Id" = 141 -- change resource id
```
### Add mapping

Add a `Darwin Core Occurrence` mapping.

![](mappings.png)

All fields should now be mapped automatically (see [this screenshot](mapping.png)), but you will need to manually assign a vocabulary value to `basisOfRecord`. In most cases this will be `Human Observation` or `Machine Observation`.

![](basisofrecord.png)

### Add metadata and publish

After entering the metadata, you should be able to publish the resource.

![](published.png)