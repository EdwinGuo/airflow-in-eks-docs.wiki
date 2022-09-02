Welcome to the airflow-in-eks-docs wiki!
import datetime
import great_expectations as ge
import great_expectations.jupyter_ux
from great_expectations.checkpoint import LegacyCheckpoint
from great_expectations.data_context.types.resource_identifiers import (
    ValidationResultIdentifier,
)

context = ge.data_context.DataContext()

# Feel free to change the name of your suite here. Renaming this will not
# remove the other one.
expectation_suite_name = "ua_spend_daily_critical_check.critical"
suite = context.get_expectation_suite(expectation_suite_name)
suite.expectations = []

batch_kwargs = {
    "bigquery_temp_table": "gcp-hopper-ua-research.ua_qa.ge_tmp_f407ac34",
    "data_asset_name": "ua_daily_spend",
    "datasource": "ua_spend_daily_validation_local",
    "query": "with total_data as (select date, channel, cost from gcp-hopper-etldata-production.warehouse.ua_spend_by_day where date = '2022-01-31')SELECT date, channel, sum(cost) as total_cost FROM total_data group by 1, 2 order by total_cost desc",
}
batch = context.get_batch(batch_kwargs, suite)
batch.head()






batch.save_expectation_suite(discard_failed_expectations=False)

results = LegacyCheckpoint(
    name="_temp_checkpoint",
    data_context=context,
    batches=[
        {
          "batch_kwargs": batch_kwargs,
          "expectation_suite_names": [expectation_suite_name]
        }
    ],
    validation_operator_name="action_list_operator"
).run()
validation_result_identifier = results.list_validation_result_identifiers()[0]
context.build_data_docs()
context.open_data_docs(validation_result_identifier)