# mapcidr

> Expand, count, slice, aggregate, and filter IP addresses and CIDR ranges.
> More information: <https://github.com/projectdiscovery/mapcidr#usage>.

- List all IP addresses in a CIDR range:

`mapcidr {{[-cl|-cidr]}} {{192.168.0.0/24}}`

- Count the IP addresses in a CIDR range:

`mapcidr {{[-cl|-cidr]}} {{192.168.0.0/16}} {{[-c|-count]}}`

- Slice a CIDR range into subnets with a given number of hosts each:

`mapcidr {{[-cl|-cidr]}} {{192.168.0.0/24}} -sbh {{64}}`

- Slice a CIDR range into a given number of subnets:

`mapcidr {{[-cl|-cidr]}} {{192.168.0.0/24}} -sbc {{4}}`

- Aggregate a list of IP addresses and CIDR ranges from a file into the fewest subnets:

`mapcidr {{[-cl|-cidr]}} {{path/to/ips.txt}} {{[-a|-aggregate]}}`

- Keep only the IP addresses that fall within the given IP addresses or ranges:

`mapcidr {{[-cl|-cidr]}} {{192.168.0.0/24}} {{[-mi|-match-ip]}} {{192.168.0.10,192.168.0.128/28}}`

- Exclude the given IP addresses or ranges from a CIDR range:

`mapcidr {{[-cl|-cidr]}} {{192.168.0.0/24}} {{[-fi|-filter-ip]}} {{192.168.0.1,192.168.0.200/29}}`

- Keep only IPv4 addresses from a file, sort them, and write them to a file:

`mapcidr {{[-cl|-cidr]}} {{path/to/ips.txt}} {{[-f4|-filter-ipv4]}} {{[-s|-sort]}} {{[-o|-output]}} {{path/to/output.txt}}`
