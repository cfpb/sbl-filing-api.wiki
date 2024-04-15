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
  "filename": "sbl-validations-pass_small.csv",
  "submitter": {
          "id": 2,
          "user_id": "ABCD-EFGH-1234-5678",
          "user_name": "Test User",
          "user_email": "testuser@somedomain.com",
          "timestamp": "2024-04-10T05:00:00",
          "action_type": "SUBMIT"
  },
  "accepter": {
       {
          "id": 3,
          "user_id": "ABCD-EFGH-1234-5678",
          "user_name": "Test User",
          "user_email": "testuser@somedomain.com",
          "timestamp": "2024-04-10T10:00:00",
          "action_type": "ACCEPT"
       }
  }
}

```