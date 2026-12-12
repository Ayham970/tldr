# cdncheck

> Identify whether domains or IP addresses belong to a CDN, cloud provider, or WAF.
> More information: <https://github.com/projectdiscovery/cdncheck#usage>.

- Check domains and IP addresses and show the detected technology:

`cdncheck {{[-i|-input]}} {{example.com,1.1.1.1}} -resp`

- Check domains and IP addresses read from `stdin`:

`cat {{path/to/hosts.txt}} | cdncheck -resp`

- Show only hosts behind a CDN:

`cdncheck {{[-i|-input]}} {{example.com,example.org}} -cdn -resp`

- Show only hosts hosted on a cloud provider:

`cdncheck {{[-i|-input]}} {{example.com,example.org}} -cloud -resp`

- Show only hosts behind a specific WAF provider:

`cdncheck {{[-i|-input]}} {{example.com,example.org}} {{[-mwaf|-match-waf]}} {{cloudflare}} -resp`

- Hide hosts that use a specific CDN provider:

`cdncheck {{[-i|-input]}} {{example.com,example.org}} {{[-fcdn|-filter-cdn]}} {{cloudfront}} -resp`

- Write the results in JSON Lines format to a file:

`cdncheck {{[-i|-input]}} {{example.com,1.1.1.1}} {{[-j|-jsonl]}} {{[-o|-output]}} {{path/to/output.jsonl}}`
