# Warrant — Privacy Policy

Last updated: 6 December 2026

Warrant is a Forge app for Jira and Confluence. It keeps a claim ledger for a Jira work item and blocks a workflow transition until every claim in that ledger is backed by evidence or waived by a person. This policy describes what the app stores, where, and how it is removed.

## What the app stores

Warrant stores its data in Atlassian Forge hosted storage, inside the Atlassian cloud. It has no server or database of its own.

- **Claim ledgers.** One ledger per Jira work item: the claim sentences extracted from the work item description and, if you give a page id, from a Confluence draft page; the evidence references linked to each claim (work item keys, page ids, DOIs, URLs); the result of each reference check; and waiver reasons typed by users.
- **Atlassian account ids.** When a person links evidence or waives a claim, the app records that person's Atlassian account id next to the decision. The app also keeps one index record per account id listing the work items whose ledgers mention it, so the id can be reported and erased.

Warrant does not fetch or store names, e-mail addresses, avatars or any other profile data.

## What leaves Atlassian

The app makes outbound requests to one external service: `api.crossref.org`, to check whether a DOI exists and who registered it. Only the DOI is sent. No claim text, account id, site name or work item content is sent to Crossref or to any other third party.

The app calls no large language model and sends no content to any AI service.

## How personal data is reported and erased

- Once a week the app reports the account ids it holds to Atlassian's personal data reporting API. If Atlassian answers that an account is closed, the app erases that account id from every ledger that mentions it and deletes the index record. The decision itself (the linked evidence or the waiver) is kept without the id.
- When a Jira work item is deleted, its ledger is deleted. The Forge platform may keep a recoverable copy of deleted storage for its standard retention period before destroying it.
- When the app is uninstalled from a site, Atlassian soft-deletes the app's Forge hosted storage for that site and destroys it at the end of the platform retention period (28 days after uninstallation, per Atlassian's Forge documentation). The app has no copy elsewhere.

## Who can see the data

Ledgers are read and changed only through the app, as the signed-in user. A user can read a ledger only if they can open the work item, and can change it only if they can edit the work item. Claims taken from a Confluence page are hidden from users who cannot open that page.

## Your requests

To ask what the app holds about you, or to ask for its removal, contact your Jira site administrator or use the contact channel below.

## Contact

Open an issue at https://github.com/rwe6445/warrant-privacy/issues. Do not include personal data in a public issue; say only that you have a privacy request and we will arrange a private channel.

## Changes

Changes to this policy are published at this address with a new date.
