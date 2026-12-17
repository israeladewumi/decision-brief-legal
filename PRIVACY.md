# Privacy Policy — Decision Brief

**Vendor:** Oluwafemi Adewumi
**App:** Decision Brief (Atlassian Forge app for Jira, with optional Confluence)
**Effective date:** 17 December 2026
**Support / privacy contact:** adewumiisrael2015@gmail.com

## What the app does

Decision Brief reads a Jira issue and its linked evidence — linked issues,
comments, and linked Confluence pages, including Teamwork Graph relationships —
and shows a decision brief (verdict, readiness score, blockers, risks, owners,
and evidence links) in the Jira issue panel. The same read-only actions are
exposed to Rovo / MCP where an admin enables them.

## Data the app accesses

The app requests only read-only Atlassian scopes:

- `read:jira-work`
- `read:page:confluence`
- `read:confluence-content.summary`
- Teamwork Graph read scopes for issues, issue status, issue comments,
  Confluence pages, and users

All requests run **as the viewing user** (`api.asUser()`), so the app can only
see content that user can already see in Jira and Confluence.

## Data storage and sharing

- **No personal data is stored by the app.** It uses no Forge storage, no
  database, and no external storage.
- **No egress.** The app makes no calls to external servers. Content is
  processed in memory inside Atlassian Forge to build the brief and is not
  sent to the vendor or any third party.
- **No writes.** The app does not create, edit, or delete Jira issues,
  comments, or Confluence pages.
- **No tracking.** The app contains no analytics, advertising, cookies, or
  tracking of its own.
- Brief content is shown only to the user who requested it, inside their
  Atlassian site. Demo data, when shown, is labelled as demo data and contains
  no real user content.

Because nothing is stored, there is no app-held personal data to export or
delete. Uninstalling the app from your Atlassian site removes its access.

## Sub-processors

None. Processing happens within Atlassian Forge under Atlassian's own terms
and privacy policy, which govern your Jira and Confluence data.

## Changes

If this policy changes, the updated version will be published at this URL with
a new effective date.

## Contact

Questions about privacy or support: adewumiisrael2015@gmail.com
