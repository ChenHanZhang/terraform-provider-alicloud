---
subcategory: "Threat Detection"
layout: "alicloud"
page_title: "Alicloud: alicloud_threat_detection_data_ingestion"
description: |-
  Provides a Alicloud Threat Detection Data Ingestion resource.
---

# alicloud_threat_detection_data_ingestion

Provides a Threat Detection Data Ingestion resource.

Data ingestion policy for Threat Analysis and Response.

For information about Threat Detection Data Ingestion and how to use it, see [What is Data Ingestion](https://next.api.alibabacloud.com/document/cloud-siem/2024-12-12/CreateDataIngestion).

-> **NOTE:** Available since v2.8.0.

## Example Usage

Basic Usage

No example is available because resource test cases were not supplied.

## Argument Reference

The following arguments are supported:
* `capacity_count` - (Optional, ForceNew, Int) The number of associated security capabilities.
* `data_ingestion_mode` - (Optional) The data ingestion mode. Valid values:
  - realtime
  - scan
* `data_ingestion_state_code` - (Optional, ForceNew) The status code of the data ingestion exception.
* `data_ingestion_type` - (Optional, ForceNew) The data ingestion type. Valid values:
  - preset
  - custom
* `data_source_editable` - (Optional) Indicates whether the data source can be edited.

-> **NOTE:** This parameter is only evaluated during resource creation, update and deletion. Modifying it in isolation will not trigger any action.

* `data_source_id` - (Optional) The ID of the data source.
* `lang` - (Optional) The language of the returned message. Valid values:
  - `zh` (default): Chinese
  - `en`: English

-> **NOTE:** This parameter is only evaluated during resource creation, update and deletion. Modifying it in isolation will not trigger any action.

* `normalization_rule_editable` - (Optional, ForceNew) Specifies whether the normalization rule is editable.
* `normalization_rule_id` - (Optional) The ID of the normalization rule.
* `product_id` - (Optional) The product ID.
* `role_for` - (Optional, Int) The user ID of the member whose perspective the administrator switches to.

-> **NOTE:** This parameter is only evaluated during resource creation, update and deletion. Modifying it in isolation will not trigger any action.

* `scan_data_source_id` - (Optional, ForceNew) The data source ID for scan mode.
* `stream_job_id` - (Optional, ForceNew) The job ID of the task flow.
* `update_time` - (Optional, ForceNew, Int) The update time.

## Attributes Reference

The following attributes are exported:
* `id` - The ID of the resource supplied above.
* `create_time` - The resource property field that represents the creation time.

## Timeouts

The `timeouts` block allows you to specify [timeouts](https://developer.hashicorp.com/terraform/language/resources/syntax#operation-timeouts) for certain actions:
* `create` - (Defaults to 5 mins) Used when create the Data Ingestion.
* `delete` - (Defaults to 5 mins) Used when delete the Data Ingestion.
* `update` - (Defaults to 5 mins) Used when update the Data Ingestion.

## Import

Threat Detection Data Ingestion can be imported using the id, e.g.

```shell
$ terraform import alicloud_threat_detection_data_ingestion.example <data_ingestion_id>
```