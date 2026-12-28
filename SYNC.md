# ARBBIT organization repository map

`arbijuie/arbitrage` (the organization monorepo / `upstream` mirror) has been **deleted**. There is no org-level git sync to keep in date. Develop and push **directly** on:

| Repo | Visibility | Role |
| --- | --- | --- |
| [`arbijuie/frontend`](https://github.com/arbijuie/frontend) | **public** | Product UI |
| [`arbijuie/backend`](https://github.com/arbijuie/backend) | private | Runtime, API, execution, ops docs |
| [`arbijuie/.github`](https://github.com/arbijuie/.github) | **public** | Org profile and release index |

The personal combined checkout `C:\Repos\arbitrage` (tip `3575bd62` at the split, remote `MarchenkoRuslan/arbitrage`) is a local/historical tree only. Do not treat it as the organization source of truth.

Do **not** push production secrets, host paths under `/home/…`, or live credentials into public repos.

## Workstation remotes (optional)

If you still have the combined local checkout:

```bash
git remote add origin https://github.com/MarchenkoRuslan/arbitrage.git   # personal, if missing
git remote add frontend https://github.com/arbijuie/frontend.git
git remote add backend https://github.com/arbijuie/backend.git
```

Do **not** add `upstream` pointing at `arbijuie/arbitrage` — that repository no longer exists.

Preferred workflow: clone `arbijuie/frontend` and `arbijuie/backend` separately and work on those remotes.

## Releases

- Public product notes: [arbijuie/frontend releases](https://github.com/arbijuie/frontend/releases)
- Org profile milestone text: `profile/README.md` and `RELEASES.md` in this repo
- Backend/ops notes: `arbijuie/backend`

## Safety

- Never force-push `main` on `arbijuie/frontend` or `arbijuie/backend` except a documented recovery.
- Do not revive `git push` to `arbijuie/arbitrage`.
