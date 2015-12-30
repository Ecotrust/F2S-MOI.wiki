< [Models](Models_and_Relationships)
#Core Measure Model

## CoreMeasure (Page)
* displayTitle
* sub_title
* main_content
* image
* order
* widget_type
* context

## Metric
* CoreMeasure(FK)
* Context
* source(FK)

## MeasureDataPoint
* Metric(FK)
* link
* value
* date
* image
