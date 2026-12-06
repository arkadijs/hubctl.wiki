**Bubble DNS is retired.** It was a hosted service that issued a free temporary subdomain under `epam.devops.delivery` (for example `ancient-conway-319.epam.devops.delivery`) when no `--domain-name` was specified. The service host no longer resolves, so the `configure` extensions and `hubctl stack init` can no longer obtain a generated domain or stack name from it.

Provide the names yourself instead:

- set `HUB_DOMAIN_NAME` (a domain under a zone you control, `<stack>.base.tld`) and `HUB_STACK_NAME` in the environment or in `.env` before running `hubctl stack init` / `hubctl configure`, or pass `--domain-name <stack>.base.tld` to `hubctl configure -r aws` / `-r azure`;
- the stack must declare the `dns.domain` parameter (`fromEnv: HUB_DOMAIN_NAME`) for the DNS zone to be managed; see [[AWS extension|AWS-extension]] and [[Azure extension|Azure-extension]].

## Leftovers you may still see

Stacks configured while the service was running have `HUB_DOMAIN_SECRET` (and `HUB_BUBBLE_DNS`) in their `.env`. The extensions still accept these options, but they are of no use without the service:

```text
Bubble DNS parameters:
  --dns-update  Request to update DNS registration

  New DNS record request:
    --parent-domain       Parent domain for stack (defaults to: epam.devops.delivery)

  Request to update DNS record:
    --domain-name         Previously issued DNS name
    --bubbles-secret-key  Secret key passed during domain name creation
```

The service endpoint is taken from `HUB_BUBBLE_DNS_URL`, so a compatible service of your own could be used; there is no other supported way to generate domains.
