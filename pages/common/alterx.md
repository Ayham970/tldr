# alterx

> Generate subdomain wordlists from known subdomains using permutation patterns.
> More information: <https://github.com/projectdiscovery/alterx#usage>.

- Generate permutations of a subdomain using the default patterns:

`alterx {{[-l|-list]}} {{api.example.com}}`

- Generate permutations from a file of subdomains and write them to a file:

`alterx {{[-l|-list]}} {{path/to/subdomains.txt}} {{[-o|-output]}} {{path/to/output.txt}}`

- Generate permutations from `stdin`:

`cat {{path/to/subdomains.txt}} | alterx`

- Estimate the number of permutations without generating them:

`alterx {{[-l|-list]}} {{path/to/subdomains.txt}} {{[-es|-estimate]}}`

- Generate permutations from a custom pattern, filling a placeholder from a wordlist:

`alterx {{[-l|-list]}} {{api.example.com}} {{[-p|-pattern]}} '\{\{word\}\}-\{\{sub\}\}.\{\{suffix\}\}' {{[-pp|-payload]}} word={{path/to/words.txt}}`

- Add words extracted from the input subdomains to the payloads:

`alterx {{[-l|-list]}} {{path/to/subdomains.txt}} {{[-en|-enrich]}}`

- Limit the number of generated subdomains:

`alterx {{[-l|-list]}} {{path/to/subdomains.txt}} -limit {{1000}}`
