# Match a router port to an IP address

1. Identify the physical port in use. On the routers in these notes, the final pair of MAC address characters varied by port.
2. Look for that port's MAC in the provider's ARP table.
3. A matching entry gives a candidate IP address. Check the age of the entry and confirm the device before treating the address as current.

An empty lookup alone cannot establish that the device has no IP address.
