```json
[
  ...
  {
        "validation": {
            "id": "E0700",
            "name": "gross_annual_revenue_flag.invalid_enum_value",
            "description": "'Gross annual revenue: NP flag' must equal 900 or 988.",
            "severity": "error"
        },
        "records": [
            {
                "record_no": 186,
                "fields": [
                    {
                        "name": "gross_annual_revenue_flag",
                        "value": ""
                    }
                ]
            },
            {
                "record_no": 187,
                "fields": [
                    {
                        "name": "gross_annual_revenue_flag",
                        "value": "99009001"
                    }
                ]
            }
        ]
    },
    {
        "validation": {
            "id": "E0720",
            "name": "gross_annual_revenue.invalid_numeric_format",
            "description": "When present, 'gross annual revenue' must be a numeric value.",
            "severity": "error"
        },
        "records": [
            {
                "record_no": 188,
                "fields": [
                    {
                        "name": "gross_annual_revenue",
                        "value": "nonNumericValue"
                    }
                ]
            },
            {
                "record_no": 189,
                "fields": [
                    {
                        "name": "gross_annual_revenue",
                        "value": "must be blank"
                    }
                ]
            }
        ]
    },
    ...
]
```