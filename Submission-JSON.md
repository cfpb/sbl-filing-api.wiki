```json
{
  "id": 14,
  "state": "SUBMISSION_ACCEPTED",
  "validation_ruleset_version": "0.1.0",
  "validation_json": [
    {
      "validation": {
        "id": "W0003",
        "name": "uid.invalid_uid_lei",
        "description": "* The first 20 characters of the 'unique identifier' should\nmatch the Legal Entity Identifier (LEI) for the financial institution.\n",
        "severity": "Warning"
      },
      "records": [
        {
          "record_no": 1,
          "uid": "000TESTFIUIDDONOTUSEXGXVID11XTC1",
          "fields": [
            {
              "name": "uid",
              "value": "000TESTFIUIDDONOTUSEXGXVID11XTC1"
            }
          ]
        },
        {
          "record_no": 2,
          "uid": "000TESTFIUIDDONOTUSEXGXVID12XTC1",
          "fields": [
            {
              "name": "uid",
              "value": "000TESTFIUIDDONOTUSEXGXVID12XTC1"
            }
          ]
        },
        {
          "record_no": 3,
          "uid": "000TESTFIUIDDONOTUSEXGXVID13XTC1",
          "fields": [
            {
              "name": "uid",
              "value": "000TESTFIUIDDONOTUSEXGXVID13XTC1"
            }
          ]
        },
        {
          "record_no": 4,
          "uid": "000TESTFIUIDDONOTUSEXGXVID14XTC1",
          "fields": [
            {
              "name": "uid",
              "value": "000TESTFIUIDDONOTUSEXGXVID14XTC1"
            }
          ]
        },
        {
          "record_no": 5,
          "uid": "000TESTFIUIDDONOTUSEXGXVID21XTC1",
          "fields": [
            {
              "name": "uid",
              "value": "000TESTFIUIDDONOTUSEXGXVID21XTC1"
            }
          ]
        },
        {
          "record_no": 6,
          "uid": "000TESTFIUIDDONOTUSEXGXVID31XTC1",
          "fields": [
            {
              "name": "uid",
              "value": "000TESTFIUIDDONOTUSEXGXVID31XTC1"
            }
          ]
        },
        {
          "record_no": 7,
          "uid": "000TESTFIUIDDONOTUSEXGXVID31XTC2",
          "fields": [
            {
              "name": "uid",
              "value": "000TESTFIUIDDONOTUSEXGXVID31XTC2"
            }
          ]
        }
      ]
    }
  ],
  "submission_time": "2024-04-08T18:20:35.049388",
  "filename": "sbl-validations-pass_small.csv",
  "submitter": null,
  "accepter": {
    "id": 1,
    "accepter": "631dbab3-4dcf-46bf-b283-55c18a3722e6",
    "accepter_name": "",
    "accepter_email": "admin1@local.host",
    "acception_time": "2024-04-08T18:27:59.254802"
  }
}

```