# When a phone behaves differently from its peers

## Compare provisioning
In Vodia, open the extension and compare the affected device with a working phone. Check the auto-provisioning URL and whether each phone is using the expected template. A T74W worked with a T54W template in one setup. Verify the model-specific keys before reusing it.

## Check which server handled the call
A phone can fail over to another server. Check the SIP flow for the affected call before assuming the usual server handled it.

## Allow for an active call
In the NetSapiens setup observed here, a resync waited for the call to finish. Check again after hang-up before repeating the request. Refresh the recordings list if a new recording is missing.
