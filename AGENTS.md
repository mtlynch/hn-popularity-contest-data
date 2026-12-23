## Excluded authors

Add a domain to the excludes.txt if it is:

- A website with multiple authors
  - Do not exclude a blog with occasional guest authors.
- Exclusively an app rather than any writing-focused website
  - Do not exclude apps that include blogs or longform writing.
- Do not add a domain if it's a subdomain of an existing domain in `data/domains-meta.csv`

When adding a domain to excludes.txt, add a comment to explain your reason for excluding it.

## Author metadata

- Write the author bio and topics so that they match the rules in `dev-scripts/validate-domains-meta`
- If the author doesn't publish a name, use the name "Anonymous."
  - Do not default to the name of the blog.
  - If the author publishes under a pseudonym, use that name.

## Sorting

- Run `dev-scripts/sort-excludes` after modifying `data/excludes.txt`
- Run `dev-scripts/sort-domains-meta` after modifying `data/domains-meta.csv`
