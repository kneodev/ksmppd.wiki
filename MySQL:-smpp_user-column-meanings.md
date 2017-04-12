This document uses the default table names, if you are using alternatives please adjust.

## smpp_user table

| column | meaning |
|--------|---------|
| system_id | The username/system-id for the bind |
| password | This is the password for the bind, passed through the PASSWORD() MySQL hashing function. Passwords are not stored in plain text! | 
| throughput | The throughput to limit the ESME to - this applies to the all the binds globally. Use 0 for unlimited. |
| default_smsc | Default SMSC ID to set if no routes match (not required) |
| default_cost | Default cost to set if no routes match (only used if prepaid) |
| enable_prepaid_billing | 0 = No, 1 = Yes |
| credit | The credit balance of the user. If credit = 5 and cost = 1, the user can send 5 messages |
| callback_url | Not yet implemented, ignore. |
| simulate | 0 = No, 1 = Yes. Whether to simulate responses (for testing purposes) |
| simulate_deliver_every | Simulate a delivery report every x submit PDU's |
| simulate_permanent_failure_every | Simulate a permanent failure every x submit PDU's |
| simulate_temporary_failure_every | Simulate a temporary failure every x submit PDU's |
| simulate_mo_every | Simulate a MO message (deliver_sm) every x submit PDU's  |
| max_binds | Max number of binds to allow for this system-id (0 = unlimited) |
| connect_allow_ip | Allowed IPs that ESME can connect from, same syntax as Kannel |