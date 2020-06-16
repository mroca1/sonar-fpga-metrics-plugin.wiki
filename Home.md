# Defining metrics

## General structure

format-metrics.json files should be composed as follows :

```json
{
	"metrics": {
		"Metric1key": {
			"name": "Metric 1 name",
			"type": "Metric 1 type"
		},


		"MetricNkey": {
			"name": "Metric N name",
			"type": "Metric N type",
			"domain": "Metric N name"
		}
	}
}
```  
Each key string should be unique. "name" and "type" properties are mandatory, while "domain" is optional. If domain property is not set, the metric will be displayed in "undefined" category. Custom metrics can be assigned to Sonarqube's predefined metrics categories : for example, a metric will be displayed in Reliability category if its domain value is set to "Reliability" (first character must be uppercased).

## The "type" parameter

Custom metrics can be of one of the following types :  
* "FLOAT" : numeric type. Uses java.lang.Double class.
* "INT" : numeric type. Uses java.lang.Integer class.
* "STRING" : String type.
* "PERCENT" : numeric type. Uses java.lang.Double class. Values are represented as percentages. Values superior to 100 are allowed.
* "MILLISEC" : numeric type. Allows to define a length in milliseconds. Uses java.lang.Long class, so it is not suitable to represent time values where the precision order is inferior to 1ms.
* "RATING" : numeric type. Uses java.lang.Integer class. A 1 value will result in a A rating, a 2 value in a B, and so on. Using ratings from A to E is recommended, since they will have a color varying from green to red in Sonarqube interface. Further ratings are only represented in grey.
* "WORK_DUR" : numeric type. Allows to define a length in minutes. Uses java.lang.Long class, so it is not suitable to represent time values where the precision order is inferior to 1 minute.
* "BOOL" : Boolean type. Can be "true" or "false" (without quotation marks in the measures.json file).

## Example file

format-metrics.json files should be composed as follows :

```json
{
	"metrics": {
		"Metric1": {
			"name": "Metric 1",
			"type": "FLOAT"
		},
		"Metric2": {
			"name": "Metric 2",
			"type": "INT"
		},
		"Metric3": {
			"name": "Metric 3",
			"type": "STRING"
		},
		"Metric4": {
			"name": "Metric 4",
			"type": "PERCENT",
			"domain":"custom"
		},
		"Metric5": {
			"name": "Metric 5",
			"type": "FLOAT",
			"domain":"custom"
		},
		"Metric6": {
			"name": "Metric 6",
			"type": "PERCENT",
			"domain":"custom"
		},
		"Metric7": {
			"name": "Metric 7",
			"type": "MILLISEC"
		},
		"Metric8": {
			"name": "Metric 8",
			"type": "RATING"
		},
		"Metric9": {
			"name": "Metric 9",
			"type": "WORK_DUR"
		},
		"Metric10": {
			"name": "Metric 10",
			"type": "BOOL"
		}
	}
}
```  

# Defining measures

## General structure

measures.json files should be composed as follows :

```json
{
	"Metric1key": "metric1value",

	"MetricNkey": "metricNvalue"
}
```
Measures files which are linked to one specific source file have the same layout. Values can be numerics, strings or booleans according to the type of the corresponding metric. If you need to represent a ratio, PERCENT and FLOAT metrics can admit an array of two numerics, the first one being the current value and the second one the maximum possible value. For example, a PERCENT metric with a value of [60,200] will be displayed as a 30% value, and a FLOAT metric with a value of [400,1000] will be displayed as a 0.4 value.

## Example file

```json
{
	"Metric1": 80,
	"Metric2": 10,
	"Metric3": "hello",
	"Metric4": [60, 200],
	"Metric5": [400, 1000],
	"Metric6": 70,
	"Metric7": 20,
	"Metric8": 30,
	"Metric9": 55,
	"Metric10": true
}
```