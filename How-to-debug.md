
Oppgaven går ut på å oppdatere docs.sesam.io.:
https://github.com/datanav/docs/
Lag ny pull request mot dette repoet.

Operational guide/instructions (“Update last seen”, sequence number..)
-	Examples of how this works, and what it does.
-	How to use execution log.
-	How does rescans work
-	How does delta-read work?




# How to debug in Sesam

## How to use execution log

In the **Execution log** tab in the portal you can see wether the pump completes or fails. In these messages you get information that will help you find the reason a pipe fails. 
i.e. if an entity is missing the *_id* parameter you will find this in the error message: 

```Target entity _id missing or is of invalid type``` 

In the Execution log you are also able to see if any entities didn't get processed, changes etc. 

```
{
  "event_type": "pump-completed",
  "metrics": {
    "entities": {
      "changes_last_run": 0,
      "entities_last_run": 0,
      "entities_per_second": 0,
      "number_of_dead_entities_last_run": 0,
      "number_of_failed_retries_last_run": 0,
      "read_errors_last_run": 0,
      "sink_time": 0,
      "source_time": 0.0030621029436588287,
      "total_changed_entities": 0,
      "total_entities": 0,
      "transform_time": 0,
      "write_errors_last_run": 0
    },
    "number_of_runs": 0,
    "runs": {
      "success": 3394
    }
  },
  "next_interval": 31.461
}
```

## How does rescans work

A Pump in Sesam is a scheduler that handles the mechanics of 'pumping' data from a source to a sink. It runs periodically or on a 'cron' schedule and reads entities from a data source and writes them to a data sink.

It's also capable of rescanning the data source from scratch at configurable points in time. If errors occur during reading or writing of entities, it will keep a log of the failed entities and in the case of writes it can retry writing an entity later.

The retry strategy is configurable in several ways and if an end state is reached for a failed entity, it can be written to a 'dead letter' dataset for further processing.



A scheduled pump running every 30 seconds but do a full rescan of the source every full hour. No retries or dead letter datasets:

```
{
    "pump": {
       "schedule_interval": 30,
       "rescan_cron_expression": "0 * * * *"
   }
}
```

### rescan_run_count (Integer(>=1)):
How many times the pump should run before scheduling a complete rescan of the source of the pipe that the pump is part of. It is mutually exclusive with the rescan_cron_expression property.	 	 
### rescan_cron_expression (String): 
A cron expression that indicates when the pump should schedule a full rescan of the source of the pipe the pump is part of. It is mutually exclusive with the rescan_run_count property.	 	 
### partial_rescan_run_count (Integer(>=1)): 
How many times the pump should run before scheduling a partial rescan of the source of the pipe that the pump is part of. Any complete rescans will take precedence if they both apply. If this property is specified then the partial_rescan_delta must also be specified.	 	 
### partial_rescan_delta (Integer(>=1)): 
This specifies the delta to perform a partial rescan of.

If the since value is an integer the value is substracted.
Example: If the since value is 12637 and the delta value is 100, then the since value will be shifted to 12537.
If the since value is a timestamp then the value in seconds is substracted.
Example: If the since value is "~t2018-04-27T15:46:40Z" and the delta value is 3600, then the since value will be shifted one hour back to "~t2018-04-27T14:46:40Z".


## How does delta-read work


## “Update last seen”, sequence number etc..
