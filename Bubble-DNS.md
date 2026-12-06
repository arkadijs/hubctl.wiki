**Bubble DNS has been removed.** It was a hosted service that issued a free temporary subdomain under `epam.devops.delivery` when no domain was given. The service no longer exists and the extensions no longer call it: the `bubble-dns` extension scripts and the options `--dns-update`, `--bubbles-secret-key` and `--parent-domain` are gone.

Use a DNS domain that you control instead:

- set `HUB_DOMAIN_NAME` (a domain under a zone you control, `<stack>.base.tld`) in the environment or in `.env` before running `hubctl stack init` / `hubctl stack configure`, or pass `--domain-name <stack>.base.tld` to `hubctl stack configure -r aws|azure|gcp`;
- the stack must declare the `dns.domain` parameter (`fromEnv: HUB_DOMAIN_NAME`) for the DNS zone to be managed; see [[AWS extension|AWS-extension]] and [[Azure extension|Azure-extension]];
- if the stack name is empty, the extensions generate a local one (`stack-` and six hex digits). The name is only a label; the domain always comes from you.

Without a domain, `hubctl stack init` and `hubctl stack configure -r gcp` stop with an error that says so. Old `.env` files may still contain `HUB_DOMAIN_SECRET` and `HUB_BUBBLE_DNS`; they are ignored and can be deleted.
