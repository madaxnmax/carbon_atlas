# Dokploy push deployment

- [x] Keep the Cloudflare-protected Dokploy API private.
- [x] Route only `main` and `development` pushes through a repository-scoped,
      outbound GitHub runner.
- [x] Dispatch Carbon ERP and MES to the branch-matched Dokploy environment.
- [ ] Install and verify the runner on the Dokploy host.
- [ ] Prove both branch mappings with GitHub Actions and Dokploy deployment
      records.
