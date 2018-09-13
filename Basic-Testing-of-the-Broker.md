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

#### Get the service catalog

Curl the service broker endpoint for the `catalog`:

```
curl http://test:test@localhost:3333/v2/catalog -H "X-Broker-API-Version: 2.14" 
```
If you have `jq` installed, for services with a single plan, you can get `service_id` and `plan_id` using the following command:

```
curl http://test:test@localhost:3333/v2/catalog -H "X-Broker-API-Version: 2.14" | jq '.services[] | {service_id: .id, plan_id: .plans[].id}'
```
this would result in a json object like the following:

```
{
  "service_id": "[SERVICE-ID]",
  "plan_id": "[PLAN-ID]"
}
```

#### Provision the service
With the `[SERVICE-ID]` and `[PLAN-ID]` from the above, the service instance can be provisioned like below:
```
curl http://test:test@localhost:3333/v2/service_instances/[INSTANCE-ID] -d '{
  "service_id": "[SERVICE-ID]",
  "plan_id": "[PLAN-ID-FROM]"
}' -X PUT -H "X-Broker-API-Version: 2.14" -H "Content-Type: application/json"
```

`[INSTANCE-ID]` should be a unique identifier for the provisioned service.

#### Deprovision the service
```
curl "http://test:test@localhost:3333/v2/service_instances/[INSTANCE-ID]?service_id=[SERVICE-ID]&plan_id[PLAN-ID] -X DELETE -H "X-Broker-API-Version: 2.14"
```