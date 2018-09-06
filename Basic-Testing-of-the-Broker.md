### Basic HOWTO for testing the broker

- Update config.json with username and password set to `test`.

- Build the binary
```
go build cmd/broker/main.go
```

- Run the broker with config and service directory
```
./main config.json services/
```

- Curl the service broker endpoint:

```
curl -u "test:test" -H "X-Broker-API-Version: 2.0" localhost:3333/v2/catalog
```

- Provision the service using the data:
```
curl http://test:test@localhost:3333/v2/service_instances/12312312412423234234 -d '{
  "service_id": "[SERVICE-ID-FROM-PREVIOUS-CALL]",
  "plan_id": "[PLAN-ID-FROM-PREVIOUS-CALL]",
  "context": {
    "platform": "cloudfoundry",
    "some_field": "some-contextual-data"
  },
  "organization_guid": "org-guid-here",
  "space_guid": "space-guid-here",
  "parameters": {
    "parameter1": 1,
    "parameter2": "foo"
  }
}' -X PUT -H "X-Broker-API-Version: 2.14" -H "Content-Type: application/json"
```