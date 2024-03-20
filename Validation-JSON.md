Validation JSON from the Client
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
    {
        "validation": {
            "id": "E2009",
            "name": "action_taken_date.date_value_conflict",
            "description": "The date indicated by 'action taken date' must occur on or after 'application date'.",
            "severity": "error"
        },
        "records": [
            {
                "record_no": 1,
                "fields": [
                    {
                        "name": "action_taken_date",
                        "value": "20011231"
                    },
                    {
                        "name": "app_date",
                        "value": "20241201"
                    }
                ]
            }
        ]
    },
    ...
]
```
Validation JSON from Dataframe.to_json
```
{
    "record_no": {"1":4,"2":5,"3":0,"4":1,...}
    "field_value":{"1":"000TESTFIUIDDONOTUSEXBXVID13XTC1","2":"000TESTFIUIDDONOTUSEXBXVID13XTC1","3":"","4":"BXUIDXVID11XTC2",...},
    "validation_severity":{"1":"error","2":"error","3":"error","4":"error",...},
    "validation_id":{"1":"E3000","2":"E3000","3":"E0001","4":"E0001",...},
    "validation_name":{"1":"uid.duplicates_in_dataset","2":"uid.duplicates_in_dataset","3":"uid.invalid_text_length","4":"uid.invalid_text_length",...},
    "validation_desc":{"1":"Any 'unique identifier' may not be used in more than one record within a small business lending application register.","2":"Any 'unique identifier' may not be used in more than one record within a small business lending application register.","3":"'Unique identifier' must be at least 21 characters in length and at most 45 characters in length.","4":"'Unique identifier' must be at least 21 characters in length and at most 45 characters in length.",...},
}