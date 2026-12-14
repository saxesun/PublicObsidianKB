# December learning log

These are field notes from specific setups. Phone codes, portal permissions and provider procedures can vary.

## December 1

- **Direct voicemail transfer.** On this phone system, press Transfer, dial 8 followed by the extension, then press Transfer again.
- **Click to dial.** A softphone can let users dial directly from practice management software. Check the browser extension setup if clicking a number does nothing.
- **MAC provisioning.** Check registration first. A blank voicemail status was a clue that the phone might be unregistered. Then check Open Accounts for MAC-based provisioning.
- **TimelyBill portal access.** Check web access separately from the user’s role, locations and invoice groups. Match each permission to the access requested.

## December 2

- **Billing periods.** The bill issued at the beginning of the month covered service for the rest of that month.
- **Fax troubleshooting.** Call the fax number first and listen for a fax tone.
- **Email-to-fax.** Put the destination fax number before the provider’s gateway domain. The pattern is `[fax number]@[gateway domain]`.

## December 3

- **Web fax.** A web fax has its own direct number (DID) even without a physical fax machine.
- **MDR fax integration.** When an MDR application handles faxing, involve its provider to troubleshoot failures within the application.

## December 4

- **Static IP handoff.** In one installation, the provider enabled the port and configured the IP. The customer then entered the assigned static settings on their router.
- **Single-service cancellation.** The notes mention Terminate and Bulk Change for individual services. Whether UTOPIA circuits follow the same process was still an open question.
- **PA systems.** This installation required an onsite dispatch for setup.
- **Email-to-fax.** Include a subject. The gateway used here required one.
- **Yealink templates.** A T74W accepted a T54W template in this setup.
- **Auto attendant.** Use the default time frame for the normal greeting and route in this setup.
- **NetSapiens resync.** The phone waited until the active call ended before resyncing. Check again after hang-up.

## December 7

- **Vodia.** Look under the extension for the phone’s IP address. Compare the auto-provisioning URL with a working phone.
- **Ticket history.** If the next check is unclear, look up earlier tickets for the same issue.

## December 8

- **ADTRAN.** In this setup, the phone system used a SIP trunk group. Check that group when tracing the connection.
- **UTOPIA speeds.** Ask what speed the port is negotiating. Compare it with the expected link speed.
- **Outbound fax.** Use the target fax number as the part of the gateway email address before the at sign.
- **Phone failover.** A phone can answer calls through a different server. Check the SIP flow to see which server actually handled the call.

## December 10

- **Internet-only termination.** The recorded sequence was to terminate the service in TimelyBill, record the change in MACD, then notify the responsible staff in the ticket. Weekend cancellation dates were allowed in this workflow.
- **Mobile calls disconnect on answer.** Turn off Wi-Fi and repeat the call over cellular. A different outcome helps narrow down the problem.

## December 14

- **VPN override.** Turning off the override alone did not disconnect the session in this setup. The value also had to be set to zero. Verify the result on the VPN server.
- **UTOPIA port limits.** Check the network port’s advanced settings for a rate limit even when the negotiated speed looks right.
