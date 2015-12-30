< [Models](Models_and_Relationships)
#Core Measure Model

## CoreMeasure (Page)
* displayTitle
* sub_title
* main_content
* image
* order
* context

## Metric
* CoreMeasure(FK)
* Context
* source(FK)
* widget_type

## MeasureDataPoint
* Metric(FK)
* link
* value
* date
* image
